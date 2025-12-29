import tkinter as tk
from tkinter import messagebox

# Funções dos botões
def save_position():
    messagebox.showinfo("Mod Menu", "Posição salva com sucesso!")

def teleport():
    messagebox.showinfo("Mod Menu", "Teleport realizado!")

# Janela principal
janela = tk.Tk()
janela.title("Mod Menu (Seguro)")
janela.geometry("260x150")
janela.resizable(False, False)
janela.configure(bg="#1e1e1e")

# Estilo
fonte = ("Arial", 10)
btn_style = {
    "font": fonte,
    "bg": "#2c2c2c",
    "fg": "white",
    "activebackground": "#3c3c3c",
    "activeforeground": "white",
    "bd": 0,
    "width": 20,
    "height": 2
}

# Botões
btn_save = tk.Button(janela, text="Save Position", command=save_position, **btn_style)
btn_save.pack(pady=10)

btn_tp = tk.Button(janela, text="Teleport", command=teleport, **btn_style)
btn_tp.pack(pady=5)

# Loop
janela.mainloop()
