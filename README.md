import os, json, time, ctypes, atexit, threading, webbrowser
import tkinter as tk
import customtkinter as ctk
import mss, cv2, psutil, comtypes
import numpy as np
from pycaw.pycaw import AudioUtilities, IAudioMeterInformation

ctk.set_appearance_mode("dark")
BG_MAIN, BG_SIDE, BG_CARD, BG_INPUT, BORDER = "#06080D", "#0B0F19", "#111726", "#080B12", "#1E293B"
GREEN, GREEN_HVR, PURPLE, PURPLE_HVR = "#1DB954", "#169C46", "#8B5CF6", "#7C3AED"
RED, RED_HVR, AMBER, TXT_MAIN, TXT_DIM = "#EF4444", "#DC2626", "#F59E0B", "#F8FAFC", "#94A3B8"

GAMES_MAP = {
    "Valorant": "VALORANT-Win64-Shipping.exe",
    "Counter-Strike 2": "cs2.exe",
    "Fortnite": "FortniteClient-Win64-Shipping.exe",
    "Call of Duty: Warzone": "cod.exe",
    "Apex Legends": "r5apex.exe",
    "League of Legends": "League of Legends.exe",
    "Overwatch 2": "Overwatch.exe",
    "Rainbow Six Siege": "RainbowSix.exe",
    "PUBG": "TslGame.exe",
    "Escape from Tarkov": "EscapeFromTarkov.exe",
    "Marvel Rivals": "Marvel-Win64-Shipping.exe",
    "Rocket League": "RocketLeague.exe",
}

class AudioCtrl:
    def __init__(self):
        self.targets = ["spotify.exe", "chrome.exe", "msedge.exe", "brave.exe", "opera.exe"]
        self.is_muted = False

    def set_browser(self, en):
        self.targets = ["spotify.exe", "chrome.exe", "msedge.exe", "brave.exe", "opera.exe"] if en else ["spotify.exe"]

    def is_running(self):
        try:
            return any((p.info["name"] or "").lower() in self.targets for p in psutil.process_iter(["name"]))
        except Exception:
            return False

    def set_vol(self, lv):
        lv = max(0.0, min(1.0, float(lv)))
        try:
            comtypes.CoInitialize()
            for s in AudioUtilities.GetAllSessions():
                if s.Process and s.Process.name().lower() in self.targets:
                    s.SimpleAudioVolume.SetMasterVolume(lv, None)
            self.is_muted = (lv < 0.2)
        except Exception:
            pass

    def peak(self, exe):
        if not exe:
            return 0.0
        try:
            comtypes.CoInitialize()
            for s in AudioUtilities.GetAllSessions():
                if s.Process and s.Process.name().lower() == exe.lower():
                    return float(s._ctl.QueryInterface(IAudioMeterInformation).GetPeakValue())
        except Exception:
            pass
        return 0.0

class Engine(threading.Thread):
    def __init__(self, audio, cb):
        super().__init__(daemon=True)
        self.audio, self.cb, self.running = audio, cb, False
        self.games = ["Valorant", "Fortnite", "Counter-Strike 2"]
        self.act_game, self.act_exe = None, None
        self.last_t, self.hold_t, self.base_del = 0.0, 1.2, 1.2
        self.hits, self.prev_gray, self.prev_mm, self.sens = [], None, None, 7

    def scan_proc(self):
        try:
            pr = {(p.info["name"] or "").lower() for p in psutil.process_iter(["name"])}
            for g in self.games:
                ex = GAMES_MAP.get(g, "").lower()
                if ex and ex in pr:
                    self.act_game, self.act_exe = g, GAMES_MAP[g]
                    return
            self.act_game = self.act_exe = None
        except Exception:
            pass

    def run(self):
        comtypes.CoInitialize()
        sct = mss.mss()
        mon = sct.monitors[1]
        lp = 0.0
        u32 = ctypes.windll.user32
        while self.running:
            try:
                now = time.time()
                if now - lp > 2.5:
                    self.scan_proc()
                    lp = now
                raw = np.array(sct.grab(mon))[:, :, :3]
                sm = cv2.resize(raw, (320, 180))
                hsv = cv2.cvtColor(sm, cv2.COLOR_BGR2HSV)
                gr = cv2.cvtColor(sm, cv2.COLOR_BGR2GRAY)

                tm_d = np.count_nonzero(cv2.inRange(hsv[6:38, 6:48], (45, 75, 75), (125, 255, 255)))
                mm_spd = float(np.mean(cv2.absdiff(self.prev_mm, gr[6:38, 6:48]))) if self.prev_mm is not None else 0.0
                self.prev_mm = gr[6:38, 6:48]
                tm_run = (tm_d >= 5 and mm_spd > 4.0)

                shf = bool(u32.GetAsyncKeyState(0x10) & 0x8000)
                keys = any(u32.GetAsyncKeyState(k) & 0x8000 for k in (0x57, 0x41, 0x53, 0x44, 0x20, 0x01, 0x02, 0x52))
                edge = float(np.mean(cv2.absdiff(self.prev_gray[20:160, 10:50], gr[20:160, 10:50]))) if self.prev_gray is not None else 0.0
                self.prev_gray = gr
                loud = (keys and not shf) or (edge > 3.5 and not shf)

                roi = hsv[20:155, 45:275]
                em = cv2.bitwise_or(
                    cv2.bitwise_or(cv2.inRange(roi, (0, 105, 105), (12, 255, 255)), cv2.inRange(roi, (165, 105, 105), (179, 255, 255))),
                    cv2.bitwise_or(cv2.inRange(roi, (128, 75, 80), (164, 255, 255)), cv2.inRange(roi, (20, 115, 125), (36, 255, 255)))
                )
                er = np.count_nonzero(em) / em.size
                spot = (max(0.0005, (11 - self.sens) * 0.00035) < er < 0.16)

                pk = self.audio.peak(self.act_exe)
                step = (not loud) and (not tm_run) and (pk > max(0.06, (11 - self.sens) * 0.022))

                if spot or step:
                    self.hits = [t for t in self.hits if now - t < 8.0] + [now]
                    self.hold_t = 5.0 if len(self.hits) >= 3 else self.base_del
                    self.last_t = now
                    if not self.audio.is_muted:
                        self.audio.set_vol(0.0)
                    why = "אויב זוהה!" if spot else "צעדים חשודים!"
                    self.cb("MUTED", f"{why} ({self.hold_t:.1f}s)", self.act_game, er, pk)
                else:
                    if self.audio.is_muted and (now - self.last_t) > self.hold_t:
                        self.audio.set_vol(1.0)
                        self.cb("SCAN", "שטח נקי — מוזיקה פעילה", self.act_game, er, pk)
                    elif not self.audio.is_muted:
                        self.cb("SCAN", "מתעלם מפעולות שלך" if loud else "דרוך לאויבים וצעדים", self.act_game, er, pk)
                time.sleep(0.1)
            except Exception:
                time.sleep(0.2)

class App(ctk.CTk):
    def __init__(self):
        super().__init__()
        self.title("MutePlay AI — Pro Gaming Audio Studio")
        self.geometry("1120x740")
        self.configure(fg_color=BG_MAIN)
        self.audio = AudioCtrl()
        self.eng = Engine(self.audio, self.on_upd)
        self.cfg = os.path.join(os.path.expanduser("~"), "muteplay_cfg.json")
        atexit.register(lambda: self.audio.set_vol(1.0))
        self.g_vars = {}
        self._ui()
        self._load()
        self.refresh()

    def _ui(self):
        side = ctk.CTkFrame(self, fg_color=BG_SIDE, width=300, corner_radius=0, border_width=1, border_color=BORDER)
        side.pack(side="left", fill="y")
        side.pack_propagate(False)

        lb = ctk.CTkFrame(side, fg_color="transparent")
        lb.pack(fill="x", padx=22, pady=(26, 18))
        ctk.CTkLabel(lb, text="▶ MUTEPLAY", font=("Segoe UI", 26, "bold"), text_color=GREEN).pack(anchor="w")
        ctk.CTkLabel(lb, text="AI TACTICAL AUDIO ENGINE", font=("Consolas", 11, "bold"), text_color=PURPLE).pack(anchor="w")

        bd = ctk.CTkFrame(side, fg_color="#12281E", corner_radius=10, border_width=1, border_color="#1E4632")
        bd.pack(fill="x", padx=20, pady=(0, 18))
        ctk.CTkLabel(bd, text="🛡️ 100% Anti-Cheat Safe\nסריקה חיצונית ללא הזרקת קוד", font=("Segoe UI", 12, "bold"), text_color=GREEN, justify="center").pack(pady=10)

        vc = ctk.CTkFrame(side, fg_color=BG_CARD, corner_radius=14, border_width=1, border_color=BORDER)
        vc.pack(fill="x", padx=20, pady=8)
        ctk.CTkLabel(vc, text="SPOTIFY LIVE VOLUME", font=("Consolas", 11, "bold"), text_color=TXT_DIM).pack(anchor="w", padx=16, pady=(12, 2))
        self.vlbl = ctk.CTkLabel(vc, text="100%", font=("Segoe UI", 30, "bold"), text_color=GREEN)
        self.vlbl.pack(anchor="w", padx=16)
        self.vbar = ctk.CTkProgressBar(vc, height=12, progress_color=GREEN, fg_color=BG_INPUT)
        self.vbar.set(1.0)
        self.vbar.pack(fill="x", padx=16, pady=(6, 14))

        tc = ctk.CTkFrame(side, fg_color=BG_CARD, corner_radius=14, border_width=1, border_color=BORDER)
        tc.pack(fill="x", padx=20, pady=8)
        ctk.CTkLabel(tc, text="AI SENSORS TELEMETRY", font=("Consolas", 11, "bold"), text_color=TXT_DIM).pack(anchor="w", padx=16, pady=(12, 6))
        self.gbadge = ctk.CTkLabel(tc, text="🔍 ממתין למשחק...", font=("Segoe UI", 13, "bold"), text_color=TXT_MAIN)
        self.gbadge.pack(anchor="w", padx=16, pady=2)
        self.vislbl = ctk.CTkLabel(tc, text="👁️ ראיית אויבים: 0.00%", font=("Consolas", 12), text_color="#A5B4FC")
        self.vislbl.pack(anchor="w", padx=16, pady=2)
        self.audlbl = ctk.CTkLabel(tc, text="🔊 שמע משחק: 0%", font=("Consolas", 12), text_color="#67E8F9")
        self.audlbl.pack(anchor="w", padx=16, pady=(2, 14))

        self.btn = ctk.CTkButton(side, text="▶  הפעל מנוע AI ברקע", fg_color=GREEN, hover_color=GREEN_HVR, text_color="#03140A", font=("Segoe UI", 16, "bold"), height=52, corner_radius=14, command=self.toggle)
        self.btn.pack(side="bottom", fill="x", padx=20, pady=22)

        main = ctk.CTkFrame(self, fg_color=BG_MAIN)
        main.pack(side="right", fill="both", expand=True, padx=22, pady=18)

        tb = ctk.CTkFrame(main, fg_color=BG_CARD, corner_radius=14, border_width=1, border_color=BORDER, height=56)
        tb.pack(fill="x", pady=(0, 14))
        tb.pack_propagate(False)
        self.banner = ctk.CTkLabel(tb, text="⚪ המנוע מוכן — חבר פלייליסט, בחר משחק ולחץ הפעל", font=("Segoe UI", 14, "bold"), text_color=TXT_DIM)
        self.banner.pack(side="right", padx=20)

        s1 = ctk.CTkFrame(main, fg_color=BG_CARD, corner_radius=16, border_width=1, border_color=BORDER)
        s1.pack(fill="x", pady=(0, 14))
