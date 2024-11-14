## ParkingLot (ParkingFloor et ParkingRow agissent selon la même logique) - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### \_\_init\_\_()
### add_spot(spot: dict[str: int])
### remove_spot(spot: dict[str: int])

## PremiumCar - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### unsubscribe()
### book()

## ParkingController - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py)
### create_new_spot(floor_number: int, row_number: int, spot_number: int) : str
### delete_spot(floor_number: int, row_number: int, spot_number: int) : str
### new_entry(floor_number: int, row_number: int, spot_number: int) : str
### new_exit(floor_number: int, row_number: int, spot_number: int) : str

## StandardCar - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### subscribe()