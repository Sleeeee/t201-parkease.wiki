## ParkingLot (ParkingFloor et ParkingRow agissent selon la même logique)
### \_\_init\_\_()
### add_spot(spot: dict[str: int])
### remove_spot(spot: dict[str: int])

## ParkingSpot
### \_\_init()\_\_
### enter(registration_plate: str) : void
### exit(registration_plate: str) : void
### book(registration_plate: str) : void
### pay(registration_plate: str, time_spent : float)

## StandardCar
### subscribe()

## PremiumCar
### unsubscribe()
### book()

## ParkingController
### create_new_spot(floor_number: int, row_number: int, spot_number: int) : str
### delete_spot(floor_number: int, row_number: int, spot_number: int) : str
### new_entry(floor_number: int, row_number: int, spot_number: int) : str
### new_exit(floor_number: int, row_number: int, spot_number: int) : str