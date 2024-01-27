### GPIO Specific Variables
- `gpio_default`: GPIOs configured during device boot.
- `gpio_default_ircut`: GPIOs set at device boot for IRCUT saftey.  De-energizes common IRCUT GPIOs to prevent damage to IRCUT coils.
- `gpio_default_net`: GPIOs configured at boot only if the device lacks a physical ethernet connection.
- `gpio_user`: General set defined by the user
- `gpio_mmc_power`: If `sd_disable` is set to `false`, these GPIOs are configured during boot to enable operations with the SD card.

- **GPIO Configuration Format:**
  - **GPIO Number**: This is a numerical identifier for the specific GPIO.
  - **Operation Mode**: This is indicated by appending a letter to the GPIO number.
    - `I` (uppercase 'i'): Configures the GPIO as an Input.
    - `O` (uppercase 'o'): Sets the GPIO as an Output with a High (logic 1) state.
    - `o` (lowercase 'o'): Sets the GPIO as an Output with a Low (logic 0) state.
    - Space Separation: Each GPIO setting must be separated by a space to distinguish individual configurations

### GPIO Specific MOTOR Variables
- **Different Format Alert**: Unlike other GPIO configurations, `gpio_motor_v` and `gpio_motor_h` use a unique format.
- **`gpio_motor_v` and `gpio_motor_h`**: These variables configure the GPIOs for vertical and horizontal motors. They use a space-separated format for GPIO numbers, each critical for managing motor operation phases. For example, `gpio_motor_v=12 13 14 15` assigns GPIOs 12 to 15 to different phases of the vertical motor's function.  These motor-specific GPIOs will be set to an input state at boot.  This setup prevents motor overheating, particularly if the unit is stuck in the bootloader, thereby ensuring motor integrity and efficient, safe operation.

### GPIO Examples
- `gpio_default=62O`:
  - This sets GPIO 62 as an Output with a High state.
- `gpio_default=62o 54O 64I`:
  - GPIO 62 is set as an Output with a Low state.
  - GPIO 54 is set as an Output with a High state.
  - GPIO 64 is configured as an Input.
  - Each GPIO configuration is distinctly separated by spaces.
- `gpio_motor_h=52 53 57 51`:
  - GPIOs 52, 53, 57, and 51 correspond to Phases A, B, C, and D of the horizontal motor, respectively.

This format provides a straightforward and efficient method for defining the state and direction (input or output) of GPIO pins in the system.
