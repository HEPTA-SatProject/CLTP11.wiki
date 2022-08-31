# 1.Mission Description
## 1.1 Mission Background
  The major threat from increased CO2 is the greenhouse effect. As a greenhouse gas, excessive CO2 creates a cover that traps the sun's heat energy in the atmospheric bubble, warming the planet and the oceans.
  One way to measure the CO2 in Space is including air quality sensor to Satellite .   
  The main objective of the mission is to Monitor the carbon dioxide in the space through satellite to understand climate change at different time, altitudes and compare the carbon dioxide content with ground station. 

## 1.2 Mission Goals
* [MG1] Establish successful measurement of CO2 concentration at specified altitude
* [MG2] Establish successful measurement of CO2 concentration at ground node
* [MG3] Relay the measured values of CO2 concentration to the Ground Station

## 1.3 Operation Overview (Sketch)
After communication is established, HK data is acquired, and CO2 data is sensed and downlinked. The CO2 data is compared with the value of the CO2 sensor at the ground station, and changes in the CO2 data at the satellite side are confirmed.
The landing is performed by parachute in anticipation of the end of the operation. After landing, the landing site is announced by LED and buzzer.

![sketch](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/sketch.png)

## 1.4 Success Criteria

![criteria](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/Criteria.png)

## 1.5 System Configuration (system diagram)
* Satellite side: A CO2 sensor, a buzzer sensor, and LEDs are mounted on the user board, and the LEDs are installed on the outer surface of each structure with wire jumpers.
* Ground station side: Consists of mbed and CO2 sensor.

![diagram](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/Diagram.png)

## 1.6 Components (additional mission sensor)
The features, model numbers and prices of the additional components are as follows.

![component](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/Component.png)

![cost](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/cost.png)


# 2. Unit Operation Check
## 2.1 Operation Check of CO2 Sensor
### 2.1.1 System Configuration
![configuration_co2_Sensor](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/configuration_co2_Sensor.png)

### 2.1.2 Verification Items (achievement goals)
CO2 data can be obtained with mbed.

### 2.1.3 Components to be prepared
CO2 sensor, mbed and USB cable

### 2.1.4 Sample Program
#### Initialization
Pin Definition

`MH_Z19 Sen(p5);`
`Serial CO2(p9,p10);`

#### Data Sensing
Execute cmd'a' to get CO2 data

`        if(rcmd=='a'){
        // get CO2 data
            //gs.printf("Command a received\r\n ");
            // setup MH-Z19C command string
            co2_command[0] = 0xff;
            co2_command[1] = 0x01;
            co2_command[2] = 0x86;
            co2_command[3] = 0x00;
            co2_command[4] = 0x00;
            co2_command[5] = 0x00;
            co2_command[6] = 0x00;
            co2_command[7] = 0x00;
            co2_command[8] = 0x79;
            for(int k = 0 ; k<9; k++){
                CO2.putc(co2_command[k]);
            }
            wait_ms(100);
            if(co2flag==1){
                gs.printf("CO2 = %04d [ppm]\r\n",(co2str[2]*256)+co2str[1]);

                initialize_CO2();
            }`

### 2.1.5 Check Result
Send cmd 'a' to mbed to get CO2 data.

![result_of_co2_check](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/co2_Check.png)

## 2.2 Operation Check of Parachute
### 2.2.1 How to Use Parachute
The folded parachute is released above the air and allowed to free-fall, causing the parachute to deploy in mid-air due to air resistance.

### 2.2.2 Verification Items ( achievement goals)
* Attach the dummy mass to the parachute and toss it into the air to check its deployment.

### 2.2.3 Components to be prepared
* Ripstop nylon (plastic bags such as garbage bags are acceptable)
* Scissors or other objects to cut
* Hole punch
* kite strings, vinyl strings, etc.
* Curing tape (string through holes to keep them from spreading)

### 2.2.4 How to Make a parachute

![how_to_make_parachute](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/how_to_make_parachute.png)

### 2.2.5 Operation check

**![confirmation_of_deployment(video)](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/Confirmation_of_deployment(video).png)**

# 3. Integrated Operation Check & Mission Implementation
## 3.1 Sequence of Mission Implementation
The mission implementation sequence is as per the following verification procedure.

* 1. Mission Data Sensing
1. Establish communication with ground stations
2. CO2 sensing (satellite confirmed acquisition at multiple locations)
3. Downlink sensing data to ground stations
4. Comparison with data acquired by ground station side CO2 sensor

* 2. End of operation (landing phase)
1. Deployment of parachute
2. LED lights and sound sensor confirm landing

## 3.2 CO2 data sensing
### 3.2.1 System Configuration
* Overall system configuration on the satellite and ground side.
![sat_and_gs_configuration](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/sat_and_GS_configuration.png)

* On the satellite side, CO2 sensor and XBee.
![configuration_sat](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/configuration_sat.png)

* The ground station consists of XBee for satellite communication, mbed for CO2 sensing, and a CO2 sensor.
![configuration_gs](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/configuration_gs.png)

### 3.2.2 Verification items (achievement goals)
* Confirms data acquisition command
* Receive command to start data acquisition
* Send sensing data to ground station

### 3.2.3 Sample Program
#### Satellite Code
> code name：CLTP_Sat_Project.cpp
Obtains HK data every 1 s and executes commands by means of interrupt flags. Switch to power-saving mode by triggering voltage and temperature.

* Confirmation of wireless communication establishment with cmd 'a’

`        //Contents of command
        if (cmdflag == 1) {
            if (rcmd == 'a') {
                sat.printf("rcmd=%c,cmdflag=%d\r\n",rcmd,cmdflag);
                com.printf("Hepta-Sat Uplink Ok\r\n");
                for(int j=0;j<5;j++){
                    com.printf("Hello World!\r\n");
                    condition = 1;
                    wait_ms(1000);
                }`

* Confirmation of HK acquisition by cmd 'b'~'d'.
    * cmd 'b': Get voltage 10 times and save to satellite SD card and downlink

`else if (rcmd == 'b') {
                sat.printf("rcmd=%c,cmdflag=%d\r\n",rcmd,cmdflag);
                com.printf("Hepta-Sat Uplink Ok\r\n");
                char str[100];
                mkdir("/sd/mydir", 0777);
                FILE *fp = fopen("/sd/mydir/satdata.txt","w");
                if(fp == NULL) {
                    error("Could not open file for write\r\n");
                }
                for(int i = 0; i < 10; i++) {
                    eps.vol(&batvol);
                    fprintf(fp,"%f\r\n",batvol);
                    condition = 1;
                    wait_ms(1000);
                }
                fclose(fp);
                fp = fopen("/sd/mydir/satdata.txt","r");
                for(int i = 0; i < 10; i++) {
                    fgets(str,100,fp);
                    com.puts(str);
                }
                fclose(fp);  `

    * cmd 'c': Get acceleration 10 times

`else if (rcmd == 'c') {        
                //Please insert your answer
                sat.printf("Command Get %d\r\n",rcmd);
                com.printf("HEPTA Uplink OK\r\n");
                sat.printf("===================\r\n");
                sat.printf("Accel sensing Mode\r\n");
                sat.printf("===================\r\n");
                for(int ii = 0; ii < 10; ii++) {
                    sensor.sen_acc(&ax,&ay,&az);
                    com.printf("AX = %f\r\n",ax);
                    com.printf("AY = %f\r\n",ay);
                    com.printf("AZ = %f\r\n",az);
                    wait(0.5);
                }`

    * cmd 'd': Get angular velocity 10 times

`else if (rcmd == 'd') {
                sat.printf("Command Get %d\r\n",rcmd);
                com.printf("HEPTA Uplink OK\r\n");
                sat.printf("===================\r\n");
                sat.printf("Gyro sensing Mode\r\n");
                sat.printf("===================\r\n");
                for(int ii = 0; ii < 10; ii++) {
                    sensor.sen_gyro(&gx,&gy,&gz);
                    com.printf("GX = %f\r\n",gx);
                    com.printf("GY = %f\r\n",gy);
                    com.printf("GZ = %f\r\n",gz);
                    wait(0.5);
                }`

* cmd ‘e’：Sensing and downlinking CO2 data (not achieved)

`else if (rcmd == 'e') {
                sat.printf("Command Get %d\r\n",rcmd);
                com.printf("HEPTA Uplink OK\r\n");
                sat.printf("===================\r\n");
                sat.printf("CO2 sensing Mode\r\n");
                sat.printf("===================\r\n");
                
                co2ppm = 42;
                for(int ii = 0; ii < 10; ii++) {
                    read_co2();
                    co2ppm = co2_str[2]*256 + co2_str[3];
                    com.printf("CO2 = %d [ppm]\r\n",co2ppm);
                    wait(0.5);
                }
            }`

#### Ground Station Code
> Code name：CLTP_GS_node_MH-Z19.cpp（Same code as the unit operation check code）**
* Send cmd 'a' to get CO2.

`        if(rcmd=='a'){
        // get CO2 data
            //gs.printf("Command a received\r\n ");
            // setup MH-Z19C command string
            co2_command[0] = 0xff;
            co2_command[1] = 0x01;
            co2_command[2] = 0x86;
            co2_command[3] = 0x00;
            co2_command[4] = 0x00;
            co2_command[5] = 0x00;
            co2_command[6] = 0x00;
            co2_command[7] = 0x00;
            co2_command[8] = 0x79;
            for(int k = 0 ; k<9; k++){
                CO2.putc(co2_command[k]);
            }
            wait_ms(100);
            if(co2flag==1){
                gs.printf("CO2 = %04d [ppm]\r\n",(co2str[2]*256)+co2str[1]);
                initialize_CO2();
            }`

### 3.2.4 Check Result
Left: Xbee at ground station (communication with satellite)
Right: mbed for sensing and CO2 sensor on the ground station side

![result_of_sat_and_GS](https://github.com/HEPTA-SatProject/CLTP11/blob/047343cca93ef81dc2bd53bc1818e7e6edaface2/result_of_sat_and_GS.png)

## 3.3 Parachute deployment/fall detection
### 3.3.1 System Configuration
* Parachute：
Although not stated in the mission goal, this item is included as additional verification item.
A plastic (resin) structure has a high possibility of breaking. A plastic bottle (dummy mass) of equivalent mass was used to simulate the situation.

* LED: 
Indicates a complete landing.
Use acceleration sensor to change light intensity according to force when landing on the ground (not achieved)

### 3.3.2 Verification items (achievement goals)
* Detecting landings.
* LEDs shall light up when an acceleration sensor is used and a landing is detected.

### 3.3.3 Sample Integration Program
The code to turn on the LED is described at the beginning of the code in Chap 3.2. Increasing the amount of light from the LED in response to acceleration and a buzzer sensor are future tasks.

### 3.3.4 Operation check
We confirmed that the LEDs were able to light up and the parachute was successfully deployed.

# Appendix：Presentation Slide
[CLTP11_G3_MissionFinalPresentation](https://github.com/HEPTA-SatProject/CLTP11/blob/3922450af59ac9d1bc7dfc08a5a305b475b35b2e/CLTP11_G3_MissionFinal.pptx)