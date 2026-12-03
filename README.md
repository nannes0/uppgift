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
class Light:
    def __init__(self, name, is_on=False, brightness=0):
        self.name = name
        self.is_on = is_on
        self.brightness = brightness

    def turn_on(self):
        self.is_on = True

    def turn_off(self):
        self.is_on = False

    def set_brightness(self, value):
        if 0 <= value <= 100:
            self.brightness = value
        else:
            print("Ljusstyrkan måste vara mellan 0 och 100.")

    def show_status(self):
        status = "på" if self.is_on else "av"
        print(f"{self.name}: {status}, ljusstyrka {self.brightness}%")


lamp1 = Light("Taklampa", False, 50)
lamp2 = Light("Skrivbordslampa", False, 80)

lamp1.turn_on()
lamp1.show_status()
lamp2.show_status()

lamp2.turn_on()
lamp2.set_brightness(30)
lamp2.show_status()

lamp1.set_brightness(150)
# -----------------------------------------------------------------------------------------------

# Övervakar tre nätverksenheter och bedömer svarstiden
class NetworkDevice:
    def __init__(self, name, ip_address, latency=0):
        self.name = name
        self.ip_address = ip_address
        self.latency = latency

    def update_latency(self, new_latency):
        self.latency = new_latency

    def check_status(self):
        if self.latency <= 50:
            return "Normal"
        elif self.latency <= 100:
            return "Varning"
        else:
            return "Kritisk"

    def show_info(self):
        print(f"{self.name} ({self.ip_address}): {self.latency} ms – {self.check_status()}")


device1 = NetworkDevice("Router", "192.168.1.1", 20)
device2 = NetworkDevice("Switch", "192.168.1.2", 75)
device3 = NetworkDevice("Server", "192.168.1.3", 130)

device1.show_info()
device2.show_info()
device3.show_info()

device1.update_latency(60)
device3.update_latency(40)
device1.show_info()
device3.show_info()
#------------------------------------------------------------------------------------------------

# Två räknare som ökas/minskas oberoende av varandra
class Counter:
    def __init__(self, value):
        self.value = value

    def increase(self):
        self.value += 1

    def decrease(self):
        self.value -= 1

    def get_value(self):
        return self.value

counter1 = Counter(10)
counter2 = Counter(20)
counter1.increase()
counter1.increase()
counter2.decrease()
print(counter1.get_value())
print(counter2.get_value())
# -----------------------------------------------------------------------------------------------

# Simulerar ett inbrottslarm med detektorer, meny och larmstatus
class Detector:
    def __init__(self, name, location):
        self.name = name
        self.location = location
        self.triggered = False

    def trigger(self):
        self.triggered = True

    def reset(self):
        self.triggered = False

    def show_status(self):
        status = "AKTIVERAD" if self.triggered else "normal"
        print(f"{self.name} ({self.location}): {status}")

    def is_triggered(self):
        return self.triggered


def show_menu():
    print("\n1. Visa alla detektorer")
    print("2. Aktivera en detektor")
    print("3. Återställ en detektor")
    print("4. Kontrollera larmstatus")
    print("5. Avsluta")


def show_all_detectors(detectors):
    for i, detector in enumerate(detectors, start=1):
        print(f"{i}. ", end="")
        detector.show_status()


def check_alarm(detectors):
    for detector in detectors:
        if detector.is_triggered():
            return True
    return False


detectors = [
    Detector("Magnetkontakt", "Entré"),
    Detector("Rörelsedetektor", "Korridor"),
    Detector("Glaskrossdetektor", "Klassrum"),
]

while True:
    show_menu()
    choice = input("Välj: ")

    if choice == "1":
        show_all_detectors(detectors)

    elif choice == "2":
        show_all_detectors(detectors)
        try:
            index = int(input("Vilken detektor ska aktiveras? ")) - 1
            detectors[index].trigger()
            print(f"{detectors[index].name} aktiverad.")
        except (ValueError, IndexError):
            print("Ogiltigt val.")

    elif choice == "3":
        show_all_detectors(detectors)
        try:
            index = int(input("Vilken detektor ska återställas? ")) - 1
            detectors[index].reset()
            print(f"{detectors[index].name} återställd.")
        except (ValueError, IndexError):
            print("Ogiltigt val.")

    elif choice == "4":
        if check_alarm(detectors):
            print("LARM AKTIVERAT")
        else:
            print("SYSTEM NORMALT")

    elif choice == "5":
        break
    else:
        print("Ogiltigt val.")
