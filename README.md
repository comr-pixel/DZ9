# DZ9


import requests
import tkinter as tk
from tkinter import messagebox

class CurrencyConverter:
    def __init__(self):
        self.url = "https://bank.gov.ua/NBUStatService/v1/statistix/exchange?json"
        self.usd_rate = self._get_usd_rate()

    def _get_usd_rate(self):
        """Отримує актуальний курс долара з API НБУ."""
        try:
            response = requests.get(self.url)
            data = response.json()
            # Шукаємо USD у списку валют
            for item in data:
                if item['cc'] == 'USD':
                    return item['rate']
            return None
        except Exception as e:
            print(f"Помилка при отриманні даних: {e}")
            return None

    def convert_to_usd(self, uah_amount):
        """Конвертує гривні в долари."""
        if self.usd_rate:
            return uah_amount / self.usd_rate
        return 0

# --- Графічний інтерфейс (GUI) ---

def calculate():
    try:
        uah = float(entry_uah.get())
        usd_result = converter.convert_to_usd(uah)
        label_result.config(text=f"{usd_result:.2f} USD", fg="#007bff")
    except ValueError:
        messagebox.showerror("Помилка", "Будь ласка, введіть коректне число")

# Створюємо об'єкт конвертера
converter = CurrencyConverter()

# Налаштування вікна
root = tk.Tk()
root.title("НБУ Конвертер")
root.geometry("300x250")
root.eval('tk::PlaceWindow . center')

# Елементи інтерфейсу
tk.Label(root, text=f"Поточний курс USD: {converter.usd_rate:.2f} грн", font=("Arial", 10, "italic")).pack(pady=10)
tk.Label(root, text="Введіть суму в грн:", font=("Arial", 11)).pack()

entry_uah = tk.Entry(root, font=("Arial", 12), justify='center')
entry_uah.pack(pady=5)

btn_convert = tk.Button(root, text="Конвертувати", command=calculate, bg="#28a745", fg="white", font=("Arial", 10, "bold"))
btn_convert.pack(pady=10)

label_result = tk.Label(root, text="0.00 USD", font=("Arial", 14, "bold"))
label_result.pack(pady=10)

root.mainloop()import requests
import tkinter as tk
from tkinter import messagebox

class CurrencyConverter:
    def __init__(self):
        self.url = "https://bank.gov.ua/NBUStatService/v1/statistix/exchange?json"
        self.usd_rate = self._get_usd_rate()

    def _get_usd_rate(self):
        """Отримує актуальний курс долара з API НБУ."""
        try:
            response = requests.get(self.url)
            data = response.json()
            # Шукаємо USD у списку валют
            for item in data:
                if item['cc'] == 'USD':
                    return item['rate']
            return None
        except Exception as e:
            print(f"Помилка при отриманні даних: {e}")
            return None

    def convert_to_usd(self, uah_amount):
        """Конвертує гривні в долари."""
        if self.usd_rate:
            return uah_amount / self.usd_rate
        return 0

# --- Графічний інтерфейс (GUI) ---

def calculate():
    try:
        uah = float(entry_uah.get())
        usd_result = converter.convert_to_usd(uah)
        label_result.config(text=f"{usd_result:.2f} USD", fg="#007bff")
    except ValueError:
        messagebox.showerror("Помилка", "Будь ласка, введіть коректне число")

converter = CurrencyConverter()


root = tk.Tk()
root.title("НБУ Конвертер")
root.geometry("300x250")
root.eval('tk::PlaceWindow . center')

# Елементи інтерфейсу
tk.Label(root, text=f"Поточний курс USD: {converter.usd_rate:.2f} грн", font=("Arial", 10, "italic")).pack(pady=10)
tk.Label(root, text="Введіть суму в грн:", font=("Arial", 11)).pack()

entry_uah = tk.Entry(root, font=("Arial", 12), justify='center')
entry_uah.pack(pady=5)

btn_convert = tk.Button(root, text="Конвертувати", command=calculate, bg="#28a745", fg="white", font=("Arial", 10, "bold"))
btn_convert.pack(pady=10)

label_result = tk.Label(root, text="0.00 USD", font=("Arial", 14, "bold"))
label_result.pack(pady=10)

root.mainloop()****
