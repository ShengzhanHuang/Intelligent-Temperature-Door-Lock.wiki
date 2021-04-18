## Hardware
The functions that need to be realized in hardware can be divided into four aspects.

**1. Infrared temperature sensor**

When nobody comes to the door, infrared temperature sensor measures room temperature. If someone is close to the door, infrared temperature sensor check body temperature of visior.

**2. Camera**

The main function of the camera is to take some identifiable photos of the visitor for the administrator.

**3. Display screen**

In contrast to an infrared temperature sensor, the display screen displays room temperature when no one is near the door. When someone approaches the door lock, a display shows the visitor's temperature. At the same time, the screen will also show the status of the door lock, whether it is open or closed.

**4. Raspberry Pi 4**

Raspberry Pi processes temperature uploaded by an infrared sensor and photos uploaded by a camera. The data is transferred to the database and the temperature data is transmitted to the display screen.

## Software

The software part is mainly to realize the administrator function. Administrators can register an account of their own in the system. After logining the system through the webpage, they can view the visitor information uploaded by the database. This includes photos of visitors and real-time temperature readings of visitors. Whether to open the door for visitors through the system is decided according to whether the temperature is normal or not.