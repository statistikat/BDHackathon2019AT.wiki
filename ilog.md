# iLog 

https://ec.europa.eu/eurostat/cros/content/i-log-data-collection_en

Asks every hour for the activities of the last hour.

* Acceleration
* Temperature
* WIFI Available
* SMS Out Event
* Linear Acceleration
* Audio mode
* BT Device
* Running Apps
* Gyroscope
* Pressure
* BLE Available
* Screen Status
* Gravity
* Humidity
* Battery Charge
* Available Notifications
* Rotation Vector
* Proximity
* Magnetic Field
* Position
* Calls Out Event
* Battery Level
* Orientation
* WIFI Connected
* SMS In Event
* Headset
* Touch events

## Data products:

ilog_overview.csv: Overview with how many lines of sensor data were collected by respondent

## Question Improvements

### Activity: Sleep

* model go to bed 
* model wake up 
  * triggers:
     * accelerometer
     * sms out
     * call out 
     * orientation
     * position
     * touch
     * linear acceleartion

