# The noise solves serious technical limitations

In the early days of digital converters and electrical metrology the engineers were really severely limited by number of bits their converter had.

This is why they came with a technical solution that sounds counterintuitive when you first time hear about it.

The principle is: you add noise to the signal in order to make the reading of the system more precise than your converter alone provides.

The trick is that you add more than just a noise you add time and repetitions.

Lets explain using 2 bit converter that covers range of o to 4 volt. Converter changes to higher state when the predefined physical level of the voltage is reached. 

## There converter faces the following limitations:
- cannot express any values smaller than zero 
- cannot express any values bigger than 4
- cannot express anything else but 0 or 1 or 2 or 3

![No Noise](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/Voltage%20Converter.png)

Now let us add a white noise.  
White noise is a noise that has the same power at every frequency. For engineering purposes we are happy with a noise that has frequencies higher than the signal under measurement, not much higher than sampling frequency we use BUT does have a perfectly random distribution of the amplitude that is somehow related to the gap between levels that our converter can express ( here assume for simplicity oscillates between -1 and 1 volt around the signal that is being measured.

![https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/Voltage%20Converter%20with%20Noise.png](With Noise)

Now we simply add a sampling frequency to the picture.






