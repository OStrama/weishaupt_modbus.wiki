# Power Map

The power map is used to calculate the heating power of the device depending on the outside temperature.

![image](https://github.com/user-attachments/assets/7fd17fe3-7072-46d7-a2f7-7cbec7df9632)


It is the maximum heating power vs. outside temperature for a given feed temperature. Internally, we use this curve to calculate the heating power from the "Leistungsanforderung". Example: for my Biblock: For feed temp 35 °C at 2,5 °C outside temp the max heat power is 10 kW. If we have 35 % "Leistungsanforderung" the heat power is 3500 Watts