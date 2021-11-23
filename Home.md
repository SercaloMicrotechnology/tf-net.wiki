# Tunable Filter
## Description
Sercalo Optical Tunable Filter is based on MEMS technology and is designed for ITU O, C and L band with 50 GHz or 100 GHz channel spacing. The highly reliable tuning mechanism uses an integrated micro-mirror with switching time below 50 ms and insertion loss below 4 dB. The component is compliant to Telcordia 1221 reliability standards and RoHS requirements 2015/863/EU.
Sercalo Tunable Filter is composed of an optical system and an electrical driver interface. The device can be independently controlled by a UART interface with TTL/CMOS voltage levels or an SMBus/I2C interface.

## UART Communication
This library is designed to communicate with the Tunable Filter with the UART protocol using a Serial Port adapter. One can use a USB to UART bridge based on CP2102 or FT232R integrated circuits which directly converts USB to UART. Those are easily available on the market for a few dollars.

## Low power mode
The device has a low power mode that permits saving current, e.g. in battery-supplied applications. User can switch between normal and low power mode using the dedicated command.
In low power mode, the DC/DC converter and the DAC are shut down, while UART and SMBus/I2C interfaces are let active. The current consumption is reduced, but the Tunable Filter cannot be operated and the optical path is open. The device enters in low power mode after each power on or reset and remains in this status until changed by the user.

# Sercalo.TF .NET Library
##  Update wavelength
~~~csharp
public static async Task ChangeWavelength(string serialport)
{
    // Use using to automatically close the device at the end.
    using (var device = Sercalo.TF.Factory.Create())
    {
        // open device
        await device.OpenAsync(serialport); 
        // set power to use device
        await device.SetPowerMode(PowerMode.Normal);
        // get wavelength range
        double min = await _device.GetMinimumWavelength();
        double max = await _device.GetMaximumWavelength();
        // initialise the central wavelength
        await device.SetWavelength((min + max)/2);
    }
}
~~~
