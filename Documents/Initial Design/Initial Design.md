# Objectives and Requirements
The DIY CMM project has the following project objectives
- Cost under 250 dollars in materials
- Have a 2m operational sphere
- Obtain an error of less than 1mm
# Packaging
To achieve a 2m operational sphere the arm must be 1m long in a straight line. Using a traditional 3 link arm, it would be advantageous to make the final link as short as possible. A reasonable link length for link 3, the final link, would be 100mm. Thus, the other two links will be 450mm. 

Copying the design of other CMM arms to achieve the highest flexibility possible, I will be using a 3E3W design. This is a term I made up that means 3 elbows & 3 wrists, to describe how the mates move. Wrists rotate about the link axial axis, and elbows rotate normal to the link axial axis.
![[Pasted image 20261225225032.png]]
For the CMM to function, we need to know each angle, which will require a rotary encoder.
# Sensor Selection
The encoder I use at each elbow and wrist is crucial for achieving the desired 1mm accuracy. The primary metrics I used for this are the number of bits the sensor supports, and the accuracy of the sensor itself. The angular error of a sensor will be calculated as follows:
$$
\Delta\theta_{total} = \frac{2\pi}{2^N} + \Delta\theta_{accuracy}
$$
Now that we know the angular error of each elbow and wrist, we can go about trying to solve the impact it has on positioning, and then use the results to select a sensor. We will do this calculation by putting the arm into a horizontal position where all links are coaxial, like in the image below. 
![[Pasted image 20261225225439.png]]

This orientation was chosen for two reasons:
- Easy to replicate and measure error in real life
- Is one of the "worst case scenarios" for CMM arm angular joint error

Using this setup also allows us to very easily do a calculation of the datum position error:
$$
\Delta P = \Delta\theta_{total}S
\\
\\
\Delta P = \Delta\theta_{total}\sqrt{1000^2 + 1000^2 + 550^2 + 100^2}
\\
\\
\Delta P = (\frac{2\pi}{2^N} + \Delta\theta_{accuracy})\sqrt{1000^2 + 1000^2 + 550^2 + 100^2}
$$
Using this formula, I got Claude to form a table of commonly available rotational encoders that might make sense for the price point and accuracy requirement. Calibrated sensor values were only considered if the calibration process would be reasonable to do at home. Those results were plotted using the formula above.

![[Pasted image 20261225230852.png]]

| Encoder  | Type           | Price, six joints | N (bits) | Accuracy (±°) | Calibrated? | Δp (mm) |
| -------- | -------------- | ----------------- | -------- | ------------- | ----------- | ------- |
| NCS32100 | Inductive chip | $116              | 20       | 0.0139        | Yes         | 0.38    |
| MT6835   | Magnetic chip  | $29               | 21       | 0.07          | Yes         | 1.9     |
| MA600A   | Magnetic chip  | $31               | 14.8     | 0.1           | Yes         | 3       |
| IPS2550  | Inductive chip | $29               | 12       | 0.36          | No          | 12      |
| AS5047P  | Magnetic chip  | $28               | 14       | 0.8           | No          | 22      |
| AS5048A  | Magnetic chip  | $47               | 14       | 0.8           | No          | 22      |
| AS5600   | Magnetic chip  | $19               | 12       | 1             | No          | 29      |

| Encoder                           | How it's calibrated                                                                                                    | Counted? |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------- |
| NCS32100                          | Built in. Steady turn below 100 rpm, no reversing.                                                                     | Yes      |
| MT6835                            | Built in. More than 64 turns at constant speed, 25-50 rpm at the slowest setting. Needs a small gearmotor.             | Yes      |
| MA600A                            | Spin at constant speed, compute 32 corrections in your own code, write them over SPI. Needs a small, smooth gearmotor. | Yes      |
| MT6835 (±0.02° mode)              | Needs a 21-bit or better optical reference encoder.                                                                    | No       |
| AS5600, AS5047P, AS5048A, IPS2550 | No built-in accuracy calibration counted, so the datasheet figure is used.                                             | No       |

The NCS32100 is the clear winner. It is the only option that could realistically meet the maximum error requirements, despite its higher cost. Since it's error is less than 50% of the maximum, this leaves room for errors due to build quality. 
# Packaging and Mechanical Deflection Analysis
Some of the key decisions that I have to make early on are regarding the sizing and materials of the links, as well as the spacing and specifications of the bearings. To do this, I made a comprehensive spreadsheet that finds the total datum point location error with regards to link deflection, bearing play and sensor error.

![[Screenshot 2026-12-26 at 21.22.09.png]]

This spreadsheet allowed me to iterate with various design properties to understand what was required to meet the target of a 1mm accuracy. Besides sensor selection, there were two properties that really impacted accuracy: bearing spacing & link material.
## Bearing Spacing

Bearing spacing, defined by "B", ended up being one of the primary drivers of the datum positional error. This is because it is present in every form of deflection, play, precision and stiffness. 

Play is the "slop" between the bearings outer race and its housing, defined by variable "C". We assume that we have a press fit interface, with minimal slop. Because of this, I accounted for a 0.02mm play once installed. 
$$
\delta_{play} = c/B
$$
![[Pasted image 20261226213537.png]]
Precision is the amount of runout occurring in the bearing, which is set by the bearing's class. This is defined by variable "e". For a P6 class bearing, which is what I anticipated on using after researching canidates and seeing if they would work. A P6 class has a 5 micrometer runout, which is what was used in the spreadsheet.
$$
\delta_{precision} = e/B
$$
![[Pasted image 20261226213524.png]]
Lastly, there is stiffness, which only accounts for the stiffness of the bearing itself, not the housing. Because the housing is being made of 3D printed plastic, this will undoubtly be inaccurate to the real situation, but it is still worth accounting for. Because the stiffness of a unknown geometry is difficult to account for, I am skipping out on defining the housing stiffness in the spreadsheet.
$$
K = \frac{1}{2}KB^2
\\
\\
\delta_{stiffness}=\frac{M}{K}
$$
![[Pasted image 20261226213502.png]]

As we can see, B is in every formula, and in stiffness it is squared. Spacing the bearings of a pivot farther apart is the most cost effective and easy way to remove slop from a pivot.

## Link Material
The second most powerful tuning nob for the design of the CMM arm was the material used in the links. Originally, the material I was going to use was PVC piping. It is easy to cut, cheap, and readily available. The only problem is that it has horrible stiffness properties which my spreadsheet quickly highlighted, showing that it would have 5.07mm of play at the datum when cantilevered horizontally.

My next idea was to use aluminum tubing with similar dimensions. It having a much greater youngs modulus was bound to decrease error by having a youngs modulus 23x higher than PVC. The results were excellent, as it reduced the play at the datum to 0.39mm, within an acceptable range. However there were two issues, it was surprisingly expensive, and also very heavy. The price for the tubing was over a hundred dollars, which made me curious about using carbon fiber.

The strength of carbon fiber for its weight is unmatched, which meant that I thought I could get similar performance with far less material, making it cheaper than aluminum. To validate my idea, I found a few canidates that would keep my 40mm OD dimension. The great news was that they were actually cheaper than aluminum, since they used only 3 plys. Additionally, it was about as strong, only having 70 microns more deflection. This was interesting, considering that it had less of a moment of inertia by having thinner walls, as well as a lower reported youngs modulus. I suppose the mass reduction of the tubes themselves reduced the loads such that these weak points didn't matter much.
# Bearing Selection
Adjusted bearing arrangement to precisely locate a shaft in a scenario without much axial misalignment and thermal expansion.

Angular contact bearing arrangement: back to back for higher tilt stiffness, due to the longer B line.
![[Pasted image 20261226120912.png]]


$$
K = \frac{1}{2}kB^2
$$
# Preliminary Forward Kinematics

First, it is important to note the notation for each wrist and elbows origin and sign. Note the following image.

![[Pasted image 20261225232924.png]]

Next, to simplify the process of finding the forward kinematic matrix, I used compound rotation matrices to describe the rotations at each elbow and wrist combination. This worked by first finding a rotation matrix for every elbow and wrist, and then using matrix multiplication to solve the compound matrix for each combined elbow and wrist before the next link. These compounded matrices, when multiplied by a matrix representing a link stood upright, allow us to solve the position at the end of each link, added up to find the datum point based on the angular inputs.

$$
T = \begin{bmatrix} A_0A_1A_2 & \mathbf{p}_3 \\ \mathbf{0} & 1 \end{bmatrix}
$$

$$
\mathbf{p}_3 = \begin{bmatrix} 0 \\ 0 \\ L_0 \end{bmatrix}
+ A_0\begin{bmatrix} 0 \\ 0 \\ L_1 \end{bmatrix}
+ A_0A_1\begin{bmatrix} 0 \\ 0 \\ L_2 \end{bmatrix}
+ A_0A_1A_2\begin{bmatrix} 0 \\ 0 \\ L_3 \end{bmatrix}
$$

$$
\begin{aligned}
A_0 &= \begin{bmatrix} \cos\theta_1\cos\theta_2 & -\sin\theta_1 & \cos\theta_1\sin\theta_2 \\ \sin\theta_1\cos\theta_2 & \cos\theta_1 & \sin\theta_1\sin\theta_2 \\ -\sin\theta_2 & 0 & \cos\theta_2 \end{bmatrix} \\[10pt]
A_1 &= \begin{bmatrix} \cos\theta_3\cos\theta_4 & -\sin\theta_3 & \cos\theta_3\sin\theta_4 \\ \sin\theta_3\cos\theta_4 & \cos\theta_3 & \sin\theta_3\sin\theta_4 \\ -\sin\theta_4 & 0 & \cos\theta_4 \end{bmatrix} \\[10pt]
A_2 &= \begin{bmatrix} \cos\theta_5\cos\theta_6 & -\sin\theta_5 & \cos\theta_5\sin\theta_6 \\ \sin\theta_5\cos\theta_6 & \cos\theta_5 & \sin\theta_5\sin\theta_6 \\ -\sin\theta_6 & 0 & \cos\theta_6 \end{bmatrix}
\end{aligned}
$$

This will be useful to calculate the position of the datum once the CMM arm is fully built, and can also be used to calculate the total range of motion of the CMM arm.