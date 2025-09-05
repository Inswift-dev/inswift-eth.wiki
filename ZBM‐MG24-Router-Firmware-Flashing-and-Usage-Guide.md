## 1.Firmware Acquisition
**Coordinator:**
 https://github.com/Inswift-dev/inswift-eth/tree/main/ZBM-MG24/coordinator

**Router:**
 https://github.com/Inswift-dev/inswift-eth/tree/main/ZBM-MG24/router


## 2.Confirm the version of the ZBM-MG24 Zigbee chip
<span style="color: #FF0000;">Please carefully verify the chip version before updating the corresponding firmware. An incorrect firmware update will cause the device to fail to work properly, and it cannot be restored by re-flashing.</span>

<img width="749" height="255" alt="image" src="https://github.com/user-attachments/assets/803d909b-baa7-4a32-b5d8-72c828935300" />

## 3. Firmware Flashing
Use any tool that supports sending Xmodem(N), Here use SecureCRT as example.

### 3.1 Set the "Quick Connect", and connect. The port can be viewed in the Management Console.
<img width="546" height="586" alt="image" src="https://github.com/user-attachments/assets/6a9d9af9-da3c-42cf-b577-6ca5c8dffcb8" />


### 3.2 Dongle Enter Bootloader Mode.
Power on the device after connecting the Boot pin to GND, or restart the device after connecting the Boot pin to GND, and release the Boot button after Dongle enters the serial port Bootloader, then enter 1.  
<img width="532" height="202" alt="image" src="https://github.com/user-attachments/assets/a0b194d9-b8b7-4f16-ba5d-1c409b142180" />

<img width="670" height="348" alt="image" src="https://github.com/user-attachments/assets/939a2597-431d-460d-aab9-9196f3ec39d8" />

### 3.3 Click “Send Xmodem(N)”, select local downloaded firmware.
**Note: You should complete this step before the end of the progress bar displayed as the character "C". Otherwise, an error will be reported, and you need to re-enter 1.**
<img width="836" height="551" alt="image" src="https://github.com/user-attachments/assets/3e14550f-2022-402d-af73-6be874f96bf7" />

### 3.4 Download completed
<img width="670" height="348" alt="image" src="https://github.com/user-attachments/assets/2d7be9d4-5177-44ff-ac6d-907d310d8e06" />
<img width="664" height="316" alt="image" src="https://github.com/user-attachments/assets/d8bc865d-b1df-41bc-8d81-e182d6a524a7" />

### 3.5 Finally, enter "2" or reboot manually.


## 4.Usage Guide
### 4.1 When the device is powered on, it immediately enters the network - scanning mode. Zigbee router devices can be added via the gateway.
**The router device has been added successfully:**

<img width="730" height="498" alt="image" src="https://github.com/user-attachments/assets/dbac80a1-5a1f-4b8e-8862-8dfc57107e33" />

### 4.2 When re-networking is required or an abnormal situation occurs, you can leave the network via the serial command "network leave" and then rejoin the network.
<img width="670" height="477" alt="image" src="https://github.com/user-attachments/assets/d219e244-c8a4-46a5-97bc-7940a406300e" />

### 4.3 Enter the serial command "plugin network-steering start 1" to start network scanning.
<img width="670" height="477" alt="image" src="https://github.com/user-attachments/assets/aafacef3-6365-48ca-86cb-e091efa86638" />




