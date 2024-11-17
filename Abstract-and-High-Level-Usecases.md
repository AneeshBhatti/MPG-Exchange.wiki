## UC1: View Fuel Efficiency Data for a Vehicle

| **Field**          | **Description**                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------|
| **Preconditions**   | The user is logged into the app, and the app has access to up-to-date fuel efficiency data for vehicles from 2021–2025. |
| **TUCBW**           | The user opens the app, and selects a specific Toyota vehicle by model and year. |
| **TUCEW**           | The app displays the fuel efficiency data for the selected vehicle, showing miles per gallon (mpg) |
| **Postcondition**   | The user can see the detailed fuel efficiency data for the selected vehicle.                     |

## UC2: Compare Fuel Efficiency of Multiple Vehicles

| **Field**          | **Description**                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------|
| **Preconditions**   | The user is logged into the app, and the app has data for at least two Toyota vehicles.          |
| **TUCBW**           | The user sees a table comparing all of the models of toyota vehicles which they can filter |
| **TUCEW**           | The app displays a side-by-side table comparison of the fuel efficiency data for the selected vehicles. |
| **Postcondition**   | The user can view the comparison of fuel efficiency for the selected Toyota vehicles.            |

## UC3: Filter Vehicles by Fuel Efficiency

| **Field**          | **Description**                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------|
| **Preconditions**   | The user is logged into the app, and the app has data for Toyota vehicles from 2021 to 2025.     |
| **TUCBW**           | The user accesses the filter options, specifies fuel efficiency criteria (e.g., minimum mpg), and applies the filter. |
| **TUCEW**           | The app filters and displays only those vehicles that meet the selected fuel efficiency criteria. |
| **Postcondition**   | The user sees a list of vehicles that match the selected fuel efficiency criteria.               |


## Usecase Expanded

| UC1. View Fuel Efficiency Data for a Vehicle |
|---------------------------------------------------------------------|
| Preconditions: The user is logged into the app, and the app has access to up-to-date fuel efficiency data for vehicles from 2021–2025. |

| Actor: Registered User | System: Fuel Efficiency App |
|------------------------|-----------------------------|
| TUCBW: The user opens the app and navigates to the vehicle selection screen. | 1. The app displays a list of Toyota vehicle models for selection. <br> 2. The user selects a specific model and year from the list. <br> 3. The app retrieves and displays the detailed fuel efficiency data (miles per gallon) for the selected vehicle. <br> 4. The app updates the display with the selected vehicle's information. |
| TUCEW: The user can view the detailed fuel efficiency data for the selected vehicle (e.g., MPG). | 1. The app ensures the data shown is accurate and up-to-date. <br> 2. If the data for the selected vehicle is unavailable, the app displays an error message. |

| Postcondition: The user can view the detailed fuel efficiency data (e.g., MPG) for the selected vehicle, or an error message is shown if no data is available. |
|------------------------|


## Diagram

![Fuel Efficiency App Diagram](https://github.com/AneeshBhatti/MPG-Exchange/blob/main/Toyota%20Usecase%20Diagram%20.png)


| **Use Case**                                        | **Functional Requirement**                                                                                      |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| UC1: View Fuel Efficiency Data for a Vehicle      | The app must provide users with detailed fuel efficiency data (miles per gallon) for all Toyota vehicles released between 2021 and 2025. |
| UC3: Filter Vehicles by Fuel Efficiency           | The app must allow users to filter vehicles based on model year, vehicle name, and trim (e.g., 4Runner 4WD, AWD, Camry XLE, etc.).       |
| UC2: Compare Fuel Efficiency of Multiple Vehicles | The app must include a feature to compare fuel efficiency across different Toyota models for the selected years (2021–2025).            |


