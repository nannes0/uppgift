# -----------------------------------------------------------------------------------------------
# Frågar efter namn och skriver ut en välkomsthälsning
def welcome_user(name):
    print(f"Välkommen {name}!")

name = input("Vad heter du? ")
welcome_user(name)
# -----------------------------------------------------------------------------------------------

# Läser in temperatur och bedömer om den är för kall, normal eller för varm
def check_temperature(temperature):
    if temperature < 18:
        return "För kallt"
    elif temperature <= 25:
        return "Normal temperatur"
    else:
        return "För varmt"

temp = float(input("Ange temperatur: "))
print(check_temperature(temp))
# -----------------------------------------------------------------------------------------------

# Räknar ut spänning, ström eller resistans enligt Ohms lag
def calculate_voltage(resistance, current):
    return resistance * current

def calculate_current(voltage, resistance):
    if resistance == 0:
        return None
    return voltage / resistance

def calculate_resistance(voltage, current):
    if current == 0:
        return None
    return voltage / current

def show_menu():
    print("\n1. Beräkna spänning")
    print("2. Beräkna ström")
    print("3. Beräkna resistans")
    print("4. Avsluta")

while True:
    show_menu()
    choice = input("Välj: ")

    if choice == "1":
        r = float(input("Resistans: "))
        i = float(input("Ström: "))
        print(f"Spänning: {calculate_voltage(r, i)} V")

    elif choice == "2":
        u = float(input("Spänning: "))
        r = float(input("Resistans: "))
        result = calculate_current(u, r)
        if result is None:
            print("Resistansen får inte vara 0.")
        else:
            print(f"Ström: {result} A")

    elif choice == "3":
        u = float(input("Spänning: "))
        i = float(input("Ström: "))
        result = calculate_resistance(u, i)
        if result is None:
            print("Strömmen får inte vara 0.")
        else:
            print(f"Resistans: {result} ohm")

    elif choice == "4":
        break
    else:
        print("Ogiltigt val.")
# -----------------------------------------------------------------------------------------------

# Visar skillnaden mellan print och return – rättad version returnerar värdet
def calculate_total(price, amount):
    total = price * amount
    return total

result = calculate_total(100, 5)
print(result + 50)
# -----------------------------------------------------------------------------------------------

# Skapar datorobjekt och visar deras info samt ansluter/kopplar från
class Computer:
    def __init__(self, name, ip_address, online=False):
        self.name = name
        self.ip_address = ip_address
        self.online = online

    def show_info(self):
        status = "online" if self.online else "offline"
        print(f"{self.name} ({self.ip_address}) – {status}")

    def connect(self):
        self.online = True

    def disconnect(self):
        self.online = False


computer1 = Computer("Server1", "192.168.1.10", True)
computer2 = Computer("Klient1", "192.168.1.20")
computer3 = Computer("Klient2", "192.168.1.21", True)

computer1.show_info()
computer2.show_info()
computer3.show_info()

computer2.connect()
computer2.show_info()
computer1.disconnect()
computer1.show_info()
# -----------------------------------------------------------------------------------------------

# Styr två lampor individuellt med på/av och ljusstyrka
