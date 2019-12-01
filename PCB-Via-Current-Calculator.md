# PCB Via Current Calculator

Calculates the current a via needs to raise its temperature over ambient per IPC-2152.

Other via properties include:

- Via capacitance
- Via inductance
- Via impedance
- Via step response
- Via DC resistance
- Via impedance
- Via resonant frequency
- Via thermal resistance
- Via voltage drop
- Via power dissipation in dBm


## PCB Via for High Speed Design

The topic of PCB via and its capacitance with reference to the High Speed design was briefly discussed
in the book Signal Integrity for PCB Designers, [here](http://referencedesigner.com/books/si/via-capacitance.php) .
The topic requires a little more in depth analysis in 1 GHz and beyond range.

Here are key points about via

* The Via is predominantly capacitive.
  The top and the bottom pads of the via are main sources of the capacitance.
  Also the inner pads are electrically coupled with ground and power planes give additional capacitance.
  We should therefore try to minimize the size of the pad.
  It will require keeping the drill size to bare minimum.
  In most PCBs, the minimum drill size is of the order of 8 mils.
  Since the typical minimum trace width is 4 mils, the diameter of the pad is typically 16 mils at the minimum.

* Enlarging the size of the antipad reduce the coupling of the pad and the drill with the ground layer and reduces the capacitance. For exact size of the antipad, a 3D simulation software should be used.

* The drill length connecting the top and the bottom pad is predominantly inductive. This creates the inductive discontinuity. The length of this inductive discontinuity is typically 0.063 inch, which corresponds to 10.7 ps, assuming the speed of propagation in inner layer to be 170 ps per inch.

* The inductive discontinuity starts playing role, when the rise time of the signal is less than 10x the electrical drill length of via. This rise time corresponds approximately to 107 ps. Whenever, time the rise time is less than about 100 ps, start considering the inductive discontinuity due to via. The lower the rise time, the more marked is the inductive discontinuity.

* As a first order approximation, the via can be modeled as a pi circuit with two capacitor and one inductor as shown in following circuit.

![viamodel](http://referencedesigner.com/blog/wp-content/uploads/2015/10/viamodel.png)

* The two capacitors correspond to the top and the bottom pads and the inductor correspond to the drill from top to the bottom.

* According to the formula, increasing the Antipad size D2, and reducing the via diameter D1 reduces the via capacitance.

* You can use the via capacitance calculator for a first order via capacitance calculator.

* The above formula assumes that the inner ground layers are continuous and forms kind of a coaxial surface around the via drill. In that sense, it over estimates the via capacitance. In other words, it assumes presence of infinite number of ground planes. It also overestimates the effect if the anti pad. The formula also assumes that the size of the pads are same in the outer as well as the inner layers.

* The via inductance does not take into account any return path for the current. If there is a nearby via, the inductance of the loop will be substantially smaller.

### Via Capacitance

As a first order the capacitance of the via can be given by the following formula.

![via-capacitance](http://referencedesigner.com/blog/wp-content/uploads/2015/10/via-capacitance.png)

Where,

er = relative dielectric constant,

D1 = diameter of the via pad in inch,

D2 = diameter of the anti-pad in inch,

T = thickness of the PCB in inch,


### Via Inductance

The Via Inducatance according to Howard Johnson can be given by the following formula
( which is not very accurate as it does not take into account the return path of the current).

![via-inductance](http://referencedesigner.com/blog/wp-content/uploads/2015/10/via-inductance.png)

Where,

d = via barrel length in inches,

h = thickness of the PCB in inches

