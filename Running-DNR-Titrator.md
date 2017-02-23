How to conduct Total Alkalinity measurements using the DNR's Mettler-Toledo Titrator in the NRB in Olympia.

![](https://seanb80.github.io/images/TAMachine/1.JPG)

- The lab is located on P1 (Basement level 1) of the Natural Resources Building in Olympia. The key for the lab is located in the aquatics section of DNR, on the 3rd floor, hanging on a hook of cubical 3416, across from Micah's cubical.

![](https://seanb80.github.io/images/TAMachine/2.JPG)

- Begin by turning the laptop on and ensuring the USB cable from the titration is attached to the laptop. Then open the LabX 2014 software located on the desktop. Then turn the titrator on using the switch located on the upper right corner of the machine.

![](https://seanb80.github.io/images/TAMachine/3.JPG)

- After the machine has turned on, and located the computer, ensure you have the proper materials.

![](https://seanb80.github.io/images/TAMachine/3b.JPG)

The proper acid to use for titration is 0.1N HCl acid, located in a jug with a red lid, and marked "For Titration". There is a second jug of acid, with a blue lid labeled "For TRIS-buffered seawater" that is 1.0N HCl and produces wildly incorrect results. Be sure to not use this.

![](https://seanb80.github.io/images/TAMachine/3a.JPG)

- Fill the small brown jar located behind and to the right of the titrator with acid. This is the titration reservoir. You'll only use ~4 mL per sample, but running out would ruin the sample run, so ensure that it is full.

![](http://owl.fish.washington.edu/scaphapoda/Sean/IMG_1921.JPG)

- After the acid jar is full, grab one of the plastic sample cups located to the left of the sink with "HgCl" written on them and place it in the sample arm. Remove the sample cup with DI water that's attached to the sample arm and place it to the side and wipe the probe and aerator with a kimwipe. Attach the empty cup. 

![](https://seanb80.github.io/images/TAMachine/6.JPG)

- With the empty cup loaded, go to the titrator screen and run an Acid Purge twice. This purges all of the acid from the pump, drawing new acid in from your fresh acid jar and hopefully purges any bubbles from the line as well. Discard the acid from the cup in the sink to the right. 

![](https://raw.githubusercontent.com/seanb80/seanb80.github.io/master/images/TAMachine/3d.JPG)

- While the acid purges, weigh out 60-80 grams of the Certified Reference Material (CRM) sample on the balance into another HgCl marked sample cup. Record this weight, we will need it in the next step. 

Note: 60-80g of sample is an important range. If the sample cup is filled too full and the acid input line is submerged, it completes an electrical circuit back to the acid pump, increasing the charge measured by the pH probe, which incorrectly interprets that as a lower pH than intended. 

Alkalinity parameters are known to a high degree of certainty for the CRMs, so it's used to ensure the machine is operating properly. Parameters for the individual batches can be found at: http://cdiac.ornl.gov/oceans/Dickson_CRM/batches.html. We'll need to know Salinity later, for the TA calculation in R.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/6.JPG?raw=true)

- After your sample is loaded, go back to the titrator screen and select "TA Titration"

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/7.JPG?raw=true)

- Pressing that brings up a setup screen where we need to input a sample name, and a sample weight. First click the right side of the ID 1 box.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/8.JPG?raw=true)

- Type in the name you'd like the sample to have and select OK. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/9.JPG?raw=true)

- That updates the Sample ID, next click the right side of the Weight box and input the weight you recorded earlier

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/10.JPG?raw=true)

- Once you've done that, you should be ready to go and press "Start" at the bottom.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/11.JPG?raw=true)

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/12.JPG?raw=true)

- Two errors will pop up, both associated with the pH probe age. Just click ok. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/13.JPG?raw=true)

- The titrator will begin by aerating the sample for 10 seconds, to ensure the sample is well mixed prior to adding acid. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/14.JPG?raw=true)

- The titrator then takes an initial reading, which may be higher than expected due to the time it takes for the sample to equilibrate with the liquid already in the pH probe. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/15.JPG?raw=true)

- The titrator then begins adding acid in 0.1 mL increments until the voltage reading from the sample is 200 mV. This should take ~ 2.0 - 2.2 mL of acid. After the sample reaches 200 mV, the titrator aerates the sample, without any additional acid being added for 6 minutes to offers any left over CO2. After the aerations step, the machine adds acid in 0.05 mL increments, until it reaches an end point of 250 mV, which is equivalent to a pH of 3.0. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/16.JPG?raw=true)

- The run is complete when the screen shows this. It should take ~ 15-16 minutes per sample. Hit ok. We're now done with the titrator, and we move over to the laptop.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/17.JPG?raw=true)
![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/18.JPG?raw=true) 

- Click the Reports tab on the left hand side of the screen. You may need to click both the Last 24 Hour and Last 3 Day buttons for the application to update with your newest readings.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/19.JPG?raw=true) 

- Click the report you're interested in, likely the one on top as that will be the newest

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/20.JPG?raw=true) 

- Hit Export in the upper right hand corner, then Export To:, and select CSV file.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/21.JPG?raw=true) 

- Hit ok, these are just character encoding options for the csv file.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/22.JPG?raw=true) 

- Name the file and select where you'd like it to save.

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/23.png?raw=true) 

- Transfer the csv file to a computer of your choice, or run the local R script Micah wrote to calculate TA from the csv file. In the line of the script you have to supply C, the concentration of the acid, located on the bottle and S, the salinity of the sample, for the CRM supplied by the UCSD CRM information site linked above. 

![](https://github.com/seanb80/seanb80.github.io/blob/master/images/TAMachine/23.png?raw=true) 

- The script outputs a single number, a TA value. Our goal was ~2232, so we were close, but not within that 10 range we'd like.

- Run 2-3 CRM samples. Ideally, the CRM samples would all be +/- 10 units from the UCSD published standard, but if not, there is the option of taking the difference from the mean of your CRM samples from the published standard, and using that as an offset for your unknowns. 

- After you feel comfortable that the CRMs are reading properly, proceed with unknown samples following the same protocol. Re-run CRMs every 5-6 unknowns, to ensure there's no probe drift or anything else odd.

