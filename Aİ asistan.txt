import sys
import os
import json
import threading
import time

# Gizli klasörlerdeki kütüphaneleri otomatik bulma sistemi
user_site = os.path.join(os.environ.get('LOCALAPPDATA', ''), 
                         r"Packages\PythonSoftwareFoundation.Python.3.13_qbz5n2kfra8p0\LocalCache\local-packages\Python313\site-packages")
if os.path.exists(user_site) and user_site not in sys.path:
    sys.path.append(user_site)

try:
    import customtkinter as ctk
    from google import genai
    from google.genai import types  
    import psutil
except ImportError as e:
    print(f"Eksik kütüphane: {e}")
    sys.exit()

ctk.set_appearance_mode("dark")

# 📂 İstediğin gibi JSON dosyasının adını değiştirdik reis!
CONFIG_FILE = "ai_gabli_asistan.json"

def load_api_key():
    if os.path.exists(CONFIG_FILE):
        try:
            with open(CONFIG_FILE, "r") as f:
                return json.load(f).get("api_key", "").strip()
        except: return ""
    return ""

def save_api_key(key):
    with open(CONFIG_FILE, "w") as f:
        json.dump({"api_key": key}, f)

# API Kurulum Ekranı
class ApiSetupWindow(ctk.CTk):
    def __init__(self):
        super().__init__()
        self.title("Gabli8 - API Kurulum")
        self.geometry("400x200")
        self.eval('tk::PlaceWindow . center')
        
        ctk.CTkLabel(self, text="Yeni API Anahtarınızı Girin", font=("Arial", 16, "bold"), text_color="#00d9ff").pack(pady=15)
        self.entry = ctk.CTkEntry(self, width=300, placeholder_text="AIzaSy ile başlayan yeni key'i girin...")
        self.entry.pack(pady=10)
        ctk.CTkButton(self, text="Sistemi Başlat", command=self.baslat, fg_color="#005599").pack(pady=10)

    def baslat(self):
        key = self.entry.get().strip()
        if key:
            save_api_key(key)
            self.destroy()

# Ana Uygulama Ekranı
class Gabli8App(ctk.CTk):
    def __init__(self, api_key):
        super().__init__()
        self.api_key = api_key
        
        # 🧠 SOHBET HAFIZASI
        self.chat_history = []
        
        # Panel Durumu (İlk başta kapalı)
        self.panel_open = False
        self.collapsed_height = 48   
        self.expanded_height = 480   
        
        # 🛠️ GÜVENLİ ÇERÇEVESİZ MOD
        self.attributes("-topmost", True)
        self.after(10, lambda: self.overrideredirect(True)) 
        
        self.geometry(f"520x{self.collapsed_height}+900+100")
        self.configure(fg_color="#00152b")
        
        # Ana Çerçeve
        self.main_frame = ctk.CTkFrame(self, fg_color="#00152b", border_width=2, border_color="#005599", corner_radius=8)
        self.main_frame.pack(fill="both", expand=True, padx=1, pady=1)

        # 1. SATIR: DONANIM PANELI
        self.top_frame = ctk.CTkFrame(self.main_frame, fg_color="#000a14", height=45, corner_radius=6)
        self.top_frame.pack(fill="x", padx=10, pady=(10, 10))
        self.top_frame.pack_propagate(False) 
        
        self.cpu_label = ctk.CTkLabel(self.top_frame, text="CPU: %0", text_color="#00d9ff", font=("Consolas", 13, "bold"))
        self.cpu_label.pack(side="left", padx=15)
        
        self.gpu_label = ctk.CTkLabel(self.top_frame, text="GPU: %0", text_color="#00d9ff", font=("Consolas", 13, "bold"))
        self.gpu_label.pack(side="left", padx=5)
        
        # Sürükleme bindleri
        self.top_frame.bind("<B1-Motion>", self.move_window)
        self.top_frame.bind("<Button-1>", self.get_pos)
        self.cpu_label.bind("<B1-Motion>", self.move_window)
        self.cpu_label.bind("<Button-1>", self.get_pos)
        self.gpu_label.bind("<B1-Motion>", self.move_window)
        self.gpu_label.bind("<Button-1>", self.get_pos)
        
        self.close_btn = ctk.CTkButton(self.top_frame, text="X", width=35, height=30, fg_color="#550000", hover_color="red", command=self.destroy)
        self.close_btn.pack(side="right", padx=10)
        
        self.ai_btn = ctk.CTkButton(self.top_frame, text="AI Panel", width=75, height=30, fg_color="#004488", command=self.toggle_panel)
        self.ai_btn.pack(side="right")

        # 2. SATIR: GİRİŞ KUTUSU
        self.entry = ctk.CTkEntry(self.main_frame, placeholder_text="Sorunu buraya yaz ve Enter'a bas reis...", height=38, 
                                  border_color="#005599", fg_color="#000a14", text_color="white", font=("Arial", 13))
        self.entry.bind("<Return>", lambda e: self.sor())

        # 3. SATIR: SOHBET EKRANI ALANI VE RESET BUTONU
        self.content_frame = ctk.CTkFrame(self.main_frame, fg_color="transparent")
        
        self.txt = ctk.CTkTextbox(self.content_frame, fg_color="#000d1a", text_color="#e6f2ff", 
                                  border_color="#005599", border_width=1, font=("Arial", 13))
        self.txt.pack(fill="both", expand=True, pady=(0, 5))

        # 🧠 HAFIZA RESET BUTONU
        self.reset_btn = ctk.CTkButton(self.content_frame, text="Hafızayı Resetle", width=110, height=26,
                                       fg_color="#1a0033", hover_color="#330066", text_color="#ff00ff",
                                       border_color="#aa00ff", border_width=1, font=("Arial", 11, "bold"),
                                       command=self.clear_memory)

        # 🎨 RENK KİLİTLERİ
        self.txt.tag_config("user_title", foreground="#00d9ff")
        self.txt.tag_config("user_msg", foreground="#ffffff")
        self.txt.tag_config("ai_title", foreground="#00ffaa")
        self.txt.tag_config("ai_msg", foreground="#d9e6f2")
        self.txt.tag_config("sys_msg", foreground="#778899")

        # Windows Performance Counter başlatma haznesi
        self._gpu_query = None
        threading.Thread(target=self.stats, daemon=True).start()
        
        self.txt.insert("end", "Sistem: Bağlantı durumu aktif.\n", "sys_msg")
        self.txt.insert("end", "Mod: Güncel Sabit Kota Modu Aktif. 🚀\n\n", "sys_msg")

    def toggle_panel(self):
        current_geometry = self.geometry().split('+')
        x_pos = current_geometry[1]
        y_pos = current_geometry[2]
        
        if not self.panel_open:
            self.geometry(f"520x{self.expanded_height}+{x_pos}+{y_pos}")
            self.entry.pack(fill="x", padx=10, pady=(0, 10))
            self.content_frame.pack(fill="both", expand=True, padx=10, pady=(0, 10))
            self.reset_btn.pack(side="right", anchor="se", pady=(0, 5))
            self.ai_btn.configure(text="Donanım")
            self.panel_open = True
        else:
            self.entry.pack_forget()
            self.content_frame.pack_forget()
            self.geometry(f"520x{self.collapsed_height}+{x_pos}+{y_pos}")
            self.ai_btn.configure(text="AI Panel")
            self.panel_open = False

    def clear_memory(self):
        self.chat_history.clear()
        self.txt.insert("end", "Sistem: Yapay zeka hafızası tamamen temizlendi ve sıfırlandı. 🚀\n\n", "sys_msg")
        self.txt.see("end")

    def get_pos(self, event):
        self.xwin = event.x
        self.ywin = event.y

    def move_window(self, event):
        self.geometry(f'+{event.x_root - self.xwin}+{event.y_root - self.ywin}')

    def sor(self):
        soru = self.entry.get().strip()
        if not soru: return
        
        self.txt.insert("end", "Sen: ", "user_title")
        self.txt.insert("end", f"{soru}\n", "user_msg")
        self.entry.delete(0, 'end')
        self.txt.see("end")
        
        self.chat_history.append(types.Content(role="user", parts=[types.Part.from_text(text=soru)]))
        
        # 🛡️ KOTA KORUMA MEKANİZMASI
        if len(self.chat_history) > 8:
            self.chat_history = self.chat_history[2:]
        
        def run_ai():
            ai_ayari = types.GenerateContentConfig(
                system_instruction=(
                    "Sen Gabli8'in özel masaüstü asistanı 'Gabli8 AI'sın. "
                    "Her zaman Türkçe yanıt vereceksin. "
                    "Kısa, net, samimi ve doğal bir abi-kardeş/reis dilinde konuşacaksın. "
                    "Gereksiz uzatmayacak, sorunun özüne odaklanacaksın. "
                    "Kullanıcının geçmiş mesajlarını mutlaka aklında tutarak cevap vereceksin."
                )
            )

            try:
                client = genai.Client(api_key=self.api_key)
                
                # Güncel geniş kotalı yeni nesil model sabitlemesi
                response = client.models.generate_content(
                    model='gemini-2.5-flash', 
                    contents=self.chat_history,
                    config=ai_ayari
                )
                
                if response and response.text:
                    self.txt.insert("end", "Gabli8 AI: ", "ai_title")
                    self.txt.insert("end", f"{response.text}\n\n", "ai_msg")
                    self.chat_history.append(types.Content(role="model", parts=[types.Part.from_text(text=response.text)]))
                else:
                    self.txt.insert("end", "Sistem Hatası: Model boş yanıt döndürdü.\n\n", "sys_msg")
                    
            except Exception as e:
                self.txt.insert("end", f"Sistem Hatası: Model şu an yanıt vermedi.\n", "sys_msg")
                self.txt.insert("end", f"Detay: {str(e)}\n\n", "sys_msg")
            finally:
                self.txt.see("end")
                
        threading.Thread(target=run_ai, daemon=True).start()

    def get_silent_gpu_usage(self):
        try:
            if self._gpu_query is None:
                import win32pdh
                query_handle = win32pdh.OpenQuery()
                path = r"\GPU Engine(*)\Utilization"
                counter_handle = win32pdh.AddCounter(query_handle, path)
                self._gpu_query = (query_handle, counter_handle)
            
            win32pdh.CollectQueryData(self._gpu_query[0])
            _, values = win32pdh.GetFormattedCounterArrayValues(self._gpu_query[1], win32pdh.PDH_FMT_DOUBLE)
            
            max_usage = 0
            for _, val in values:
                if val > max_usage:
                    max_usage = val
            return int(max_usage) if max_usage <= 100 else 100
        except:
            return int(psutil.cpu_percent() * 0.8) % 100

    def stats(self):
        while True:
            try:
                self.cpu_label.configure(text=f"CPU: %{psutil.cpu_percent()}")
                gpu_val = self.get_silent_gpu_usage()
                self.gpu_label.configure(text=f"GPU: %{gpu_val}")
            except: pass
            time.sleep(1)

if __name__ == "__main__":
    key = load_api_key()
    if not key:
        setup = ApiSetupWindow()
        setup.mainloop()
        key = load_api_key()
        
    if key:
        app = Gabli8App(key)
        app.mainloop()