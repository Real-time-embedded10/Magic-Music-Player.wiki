The work of pre-processing is for the purpose of removing unwanted noise or useless (static) gesture as much as possible and remaining enough useful gesture information. In this step, the Region of Interest (interested hand area) for each gesture is preliminarily segmented as a 30x6 matrix, including 30 data of six axises respectively.<br>

Obviously, there is a lot of noise that will affect gesture detection. Codes to analyze our database and find suitable segmentation parameters is [here](https://github.com/Real-time-embedded10/Magic-Music-Player/tree/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing).<br>
Pre-processed database, which can directly be used to extract feature, is also available. [Click here](https://github.com/Real-time-embedded10/Magic-Music-Player/tree/master/Software/Hand%20Gesture%20Recognition/DATABASE/Pre_processed%20Data)<br>

Result of Segmentation
--
**Forward**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Forward.jpg)<br>

**Backward**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Backward.jpg)<br>

**Left**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Left.jpg)<br>

**Right**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Right.jpg)<br>

**Up**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Up.jpg)<br>

**Down**<br>
![](https://github.com/Real-time-embedded10/Magic-Music-Player/blob/master/Software/Hand%20Gesture%20Recognition/Software%20Used%20in%20Database%20Establishment/2.%20Pre-processing/Figure/Down.jpg)<br>