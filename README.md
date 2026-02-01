nano parking_management_system.py
# Urban City Parking Management System

## 1. Problem Analysis & Requirements

Urban City Parking owns a building with 300 parking spaces. The system must manage vehicle parking efficiently.

### System Requirements:
1. Vehicle entry and exit tracking.
2. Automated fee calculation.
3. Monthly pass validation.
4. Single entry parking.
5. Space allocation and availability tracking.
6. Peak, off-peak and weekend pricing strategies.

---

## 2. Object-Oriented Design Explanation

The system is designed using OOP concepts.

### Encapsulation
Each class stores its own data and provides methods to control access.

### Inheritance
Pricing strategies inherit from PricingStrategy abstract base class.

### Polymorphism
Different pricing strategies implement calculate_fee() differently.

### Abstraction
Abstract Base Class ensures pricing rules are enforced.

---

## 3. Class Structure

PricingStrategy (ABC)  
PeakPricing  
OffPeakPricing  
WeekendPricing  
Vehicle  
ParkingSpace  
ParkingLot  
ParkingTicket  
MonthlyPass  

---

from abc import ABC, abstractmethod
from datetime import datetime

# ------------------ Pricing Strategy (ABC) ------------------
class PricingStrategy(ABC):
    @abstractmethod
    def calculate_fee(self, duration, vehicle_type):
        pass


class PeakPricing(PricingStrategy):
    def calculate_fee(self, duration, vehicle_type):
        rate = 5
        return duration * rate


class OffPeakPricing(PricingStrategy):
    def calculate_fee(self, duration, vehicle_type):
        rate = 3
        return duration * rate


class WeekendPricing(PricingStrategy):
    def calculate_fee(self, duration, vehicle_type):
        rate = 4
        return duration * rate


# ------------------ Vehicle Classes ------------------
class Vehicle:
    def __init__(self, vehicle_id, vehicle_type):
        self.vehicle_id = vehicle_id
        self.vehicle_type = vehicle_type


class Car(Vehicle):
    def __init__(self, vehicle_id):
        super().__init__(vehicle_id, "Car")


class Bike(Vehicle):
    def __init__(self, vehicle_id):
        super().__init__(vehicle_id, "Bike")


# ------------------ Parking Space ------------------
class ParkingSpace:
    def __init__(self, space_id):
        self.space_id = space_id
        self.is_occupied = False


# ------------------ Parking Lot ------------------
class ParkingLot:
    def __init__(self, total_spaces=300):
        self.spaces = [ParkingSpace(i+1) for i in range(total_spaces)]

    def allocate_space(self):
        for space in self.spaces:
            if not space.is_occupied:
                space.is_occupied = True
                return space.space_id
        return None

    def release_space(self, space_id):
        for space in self.spaces:
            if space.space_id == space_id:
                space.is_occupied = False

    def available_spaces(self):
        return sum(1 for s in self.spaces if not s.is_occupied)


# ------------------ Monthly Pass ------------------
class MonthlyPass:
    def __init__(self, pass_number):
        self.pass_number = pass_number

    def validate(self):
        return self.pass_number.startswith("MP") and len(self.pass_number) == 6


# ------------------ Parking Ticket ------------------
class ParkingTicket:
    def __init__(self, vehicle, pricing_strategy, space_id):
        self.vehicle = vehicle
        self.pricing_strategy = pricing_strategy
        self.space_id = space_id
        self.entry_time = datetime.now()

    def close_ticket(self):
        exit_time = datetime.now()
        duration = (exit_time - self.entry_time).seconds / 3600
        fee = self.pricing_strategy.calculate_fee(duration, self.vehicle.vehicle_type)
        return round(duration, 2), round(fee, 2)


# ------------------ Main Program ------------------
def main():
    parking_lot = ParkingLot(300)
    tickets = {}

    while True:
        print("\n====== Urban City Parking Management System ======")
        print("1. Vehicle Entry")
        print("2. Vehicle Exit")
        print("3. Monthly Pass Entry")
        print("4. Exit Program")

        choice = input("Select option: ")

        # -------- Vehicle Entry --------
        if choice == "1":
            vid = input("Enter Vehicle Number: ")
            vtype = input("Vehicle Type (car/bike): ").lower()

            if vtype == "car":
                vehicle = Car(vid)
            elif vtype == "bike":
                vehicle = Bike(vid)
            else:
                print("Invalid vehicle type.")
                continue

            print("\nSelect Pricing Type:")
            print("1. Peak")
            print("2. Off-Peak")
            print("3. Weekend")
            p = input("Enter choice: ")

            if p == "1":
                pricing = PeakPricing()
            elif p == "2":
                pricing = OffPeakPricing()
            elif p == "3":
                pricing = WeekendPricing()
            else:
                print("Invalid pricing choice.")
                continue

            space = parking_lot.allocate_space()

            if space is None:
                print("Parking Full!")
                continue

            ticket = ParkingTicket(vehicle, pricing, space)
            tickets[vid] = ticket

            print(f"\nVehicle Parked at Space: {space}")
            print(f"Available Spaces: {parking_lot.available_spaces()}")

        # -------- Vehicle Exit --------
        elif choice == "2":
            vid = input("Enter Vehicle Number: ")

            if vid not in tickets:
                print("Invalid Ticket.")
                continue

            ticket = tickets[vid]
            duration, fee = ticket.close_ticket()

            parking_lot.release_space(ticket.space_id)
            del tickets[vid]

            print("\n----- Parking Receipt -----")
            print(f"Vehicle: {vid}")
            print(f"Duration: {duration} hours")
            print(f"Parking Fee: ${fee}")
            print(f"Available Spaces: {parking_lot.available_spaces()}")

        # -------- Monthly Pass --------
        elif choice == "3":
            pass_no = input("Enter Monthly Pass Number: ")
            mp = MonthlyPass(pass_no)

            if mp.validate():
                print("Monthly Pass Valid. Parking Allowed. Fee = $0")
            else:
                print("Invalid Monthly Pass!")

        # -------- Exit --------
        elif choice == "4":
            print("Thank you for using Urban City Parking System.")
            break

        else:
            print("Invalid option. Try again.")


if __name__ == "__main__":
    main()
