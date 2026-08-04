# Self Watering Plant Pot
### Video of Prototype Demonstration
[Demonstration Video](https://youtu.be/XoYCAId89U0)
### Video Of Prototype Explanation
[Technical Analysis Video](https://youtu.be/DWOrNa20G5o)

### Specifications
When the code is first loaded, a blue LED, representing idle mode, turns on along with
the I2C screen saying that our status is good. The code then waits for the water button,
interrupt, to be pressed.   

When pressed, it moves into the pump sequence function in the code, which turns the 
Yellow LED on, reads ”Filling” on LCD, and activates the submerged water pump through 
a transistor connecting it to ground. The pump pushes water via a tube to a cup with 
water level sensor taped inside. Once the water reaches the specified height, the 
sensor talks back to the system to tell it to deactivate the pump.  

If the right amount of water is reached, a filling complete message is shown along with
the green LED activating. If not enough water is sent through, the micro-controller sends
an error message and flashes a red light. Both the success and error messages last for about
5 seconds before the system returns to idle mode, while maintaining a message that tells the
user whether the last attempt to water was a success or a failure.

### Operating Procedures
• Supply power to micro-controller  

• Connect the pump tube to the cup and make sure sensor is in place  

• Press water button  

• Wait for pumping sequence to finish  

• Take cup and pour water on plan  

### Known Limitations
• A timing sequence is not yet created, so no self watering is available yet  

• Water has to be manually added, there is no self pour yet.  

• Code is not set up to hold different values for different kinds of plants

### Parts List
• NUCLEO L476RG  

• 4 - 330k Resistors  

• 1 - 1k Resistor  

• Submersible 3V DC Water Pump  

• WWZMDiB water level sensor  

• PN2222 transistor

### Schematic
<img width="703" height="503" alt="AdobeExpressPhotos_3c2edff341d649d2a137096bae35e193_CopyEdited" src="https://github.com/user-attachments/assets/4b5cc1b4-c348-44ab-b4b5-80b3c02d9d8c" />

### Working Prototype
<img width="579" height="321" alt="AdobeExpressPhotos_3d806d43c9fe48d5b39552b0303d87c6_CopyEdited" src="https://github.com/user-attachments/assets/a26a3738-3bae-4f93-8f71-a3e1c1ef7bc4" />
<img width="575" height="314" alt="AdobeExpressPhotos_9729208f34ff4df3bab9cb62b0a7b6cb_CopyEdited" src="https://github.com/user-attachments/assets/10009963-fb69-422a-a17e-4a444a89b2e4" />





