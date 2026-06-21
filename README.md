# Module-2-Exercise-1
# Module 2 - Exercise 1 - Akilou Mounkaila
# Hazel's Housecleaning Service Charge Calculator

# Named constants
BASE_FEE = 40
BATHROOM_RATE = 15
OTHER_RATE = 10

# --- Collect Input ---
lastName = input("Enter the customer's last name: ")
numBathrooms = int(input("Enter the number of bathrooms to clean: "))
numOtherRooms = int(input("Enter the number of other rooms to clean: "))

# --- Process / Calculations ---
bathroomCost = numBathrooms * BATHROOM_RATE
otherRoomCost = numOtherRooms * OTHER_RATE
totalCost = BASE_FEE + bathroomCost + otherRoomCost

# --- Display Output ---
print("\n--- Hazel's Housecleaning Service Charge ---")
print(f"Customer: {lastName}")
print(f"Bathrooms: {numBathrooms} at ${BATHROOM_RATE} each = ${bathroomCost}")
print(f"Other rooms: {numOtherRooms} at ${OTHER_RATE} each = ${otherRoomCost}")
print(f"Base service fee: ${BASE_FEE}")
print(f"TOTAL SERVICE CHARGE: ${totalCost}")
print("Program complete.")
