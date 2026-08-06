The Embeddable widget use Browser WebRTC API for voice transmission. To track voice issue, it is required to collect WebRTC logs.

To collect:

1. Open `chrome://webrtc-internals/` page in Browser (Or `edge://webrtc-internals/` for Edge).
<img width="829" alt="image" src="https://github.com/user-attachments/assets/b3eba35a-cbca-4eb1-8ccc-608307b2ad15" />

2. Toggle "Enable diagnostic audio recordings"

It will prompt user to select a path to save log files. Create a new folder for it

<img width="650" alt="image" src="https://github.com/user-attachments/assets/8928d0d7-e529-4afe-97b0-7376d3f528b4" />

3. Keep the `chrome://webrtc-internals/` **OPENED**, and go to the Embeddable widget to reproduce the issue

4. Once the issue **reproduced**, go back to `chrome://webrtc-internals/` page

5. Click "Download the WebRTC internal dump" to save `webrtc_internals_dump` file. 

<img width="722" alt="image" src="https://github.com/user-attachments/assets/806376be-a569-4a44-9c2b-9b231fff84cf" />

6. For new Chrome version, Click "Download the rtcstats dump" to save `rtcstats_dump` file.
<img width="809" height="168" alt="image" src="https://github.com/user-attachments/assets/09dddae1-3edd-4e1c-a932-66a454d76970" />


7. Go to the folder that you create in Step 2

<img width="785" alt="image" src="https://github.com/user-attachments/assets/32b9cfe6-e5bf-40d6-bf8a-6961657daa90" />


8. Upload all files in the folder, `webrtc_internals_dump` and `rtcstats_dump` file to Google drive, and share them to RingCentral developer support




