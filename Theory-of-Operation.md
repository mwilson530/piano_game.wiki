

I quickly realized that this project was going to be much more difficult than I initially anticipated since it is not possible to use analog pins as interrupt pins. For the game portion of the project to work as I wanted I would need the interrupt functionality and not be able to simply use polling. The Arduino has two interrupt pins, pin 2 and 3, and they are both digital pins meaning they will only operate if given a full 5V signal. The picture below shows a potential solution to this issue. 
![image (1)](https://user-images.githubusercontent.com/98540422/167708898-ad7f36ec-4d92-44fe-99f5-ff0ec1d1e776.png)
The picture demonstrates how I used an op-amp to output a 5V signal to the arduino's interrupt pin whenever the circuit is completed using the ground strap and a banana. 