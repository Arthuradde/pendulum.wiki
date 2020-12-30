### POST /parameters

#### Description
Set the starting parameters for the simulation, needed before starting the simulation.
Return the x and y position corresponding to those parameters.

#### Request body
| Name | Description |
| :------------- | :----------: |
| initial_angular_offset | Starting angle of the pendulum |
| mass | Mass of the pendulum |
| string_length | Length of the string |
| maximum_wind_factor | Maximum absolute value of the wind |

#### Request response
Same as the `GET /position request`
| Name | Description |
| :------------- | :----------: |
| x_position | Position on the x-axis |
| y_position | Position on the y-axis |
| angular_offset | Current angle of the pendulum |
| wind_factor | Current value of the wind |


### GET /position

#### Description
Get the current position of the pendulum, along with the wind factor.

#### Request response
| Name | Description |
| :------------- | :----------: |
| x_position | Position on the x-axis |
| y_position | Position on the y-axis |
| angular_offset | Current angle of the pendulum |
| wind_factor | Current value of the wind |

### POST /simulation/play

#### Description
Start the simulation, or resume it if it had been paused.
The starting parameters must have been set with `POST /parameters` first.

### POST /simulation/pause

#### Description
Pause the simulation

### POST /pythonScript

#### Description
Send the simulation parameters to generate a python script.
The resulting python script will be created in the server folder under the name `simulation.py`

#### Request body
| Name | Description |
| :------------- | :----------: |
| initial_angular_offset | Starting angle of the pendulum |
| mass | Mass of the pendulum |
| string_length | Length of the string |
| maximum_wind_factor | Maximum absolute value of the wind |
