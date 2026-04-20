1. Right click at the widget/app, and select Inspect to open Chrome/Edge developer tool. 
2. Click more icon in developer tool, undock the developer tool into separate window

* For Chrome:

<img width="668" alt="PastedGraphic-1" src="https://github.com/ringcentral/ringcentral-embeddable/assets/7036536/597360b2-1b2f-41de-9dc3-1faea2da0770">

* From Edge:

<img width="630" height="217" alt="image" src="https://github.com/user-attachments/assets/78cc4f13-ca75-41ca-9736-32e962ca4431" />

**For Embeddable 3.x build**
> the web phone is running in independent shared worker. So also need to open shared worker's developer tool:
   In browser address bar input `chrome://inspect/#workers` URI (for Edge, input `edge://inspect/#workers`) to to worker developer page, Inspect on share worker with name "ringcentral-webphone-shared-sip-client" to open another developer tool. (The worker is only showed after RingCentral web phone connected.

<img width="437" height="355" alt="image" src="https://github.com/user-attachments/assets/531a95ae-b952-4ec7-82fb-185a5b1d27c6" />


3. Click settings, and select show timestamp in console

<img width="652" alt="PastedGraphic-3" src="https://github.com/ringcentral/ringcentral-embeddable/assets/7036536/6a21ba8b-b3bf-4100-a416-08f6151323c3">

4. Go to Console panel, click settings and select preserve log

<img width="664" alt="PastedGraphic-2" src="https://github.com/ringcentral/ringcentral-embeddable/assets/7036536/f47fb8d0-62f8-4901-81c8-15a5a5e8b8de">

5. Go to network, also select preserve log

<img width="440" alt="PastedGraphic-4" src="https://github.com/ringcentral/ringcentral-embeddable/assets/7036536/69e672a7-edf3-4b42-8b4a-a33f2f57b7bc">

6. Keep the developer tool opened, and use the integration as you do previously. You can put it in background, so it will not effect your work. 
  
7. Refresh the page with the widget. Use it as normal in the widget, and see if the issue can be reproduced.  If you are collecting logs for **multiple tabs**, do 1-7 for every tab with the widget integration, then you will have multiple chrome developer tool window opened.
8. If the issue is not reproduced, keep use it until you find the issue is reproduced.
9. Once the issue is reproduced, go back to Chrome developer tool
10. Go to Console panel, right click at logs and select “Save as” to save log file

<img width="507" alt="PastedGraphic-5" src="https://github.com/ringcentral/ringcentral-embeddable/assets/7036536/ae995d1c-74a2-40cb-82cf-14283401c887">

11. Go to network panel of developer tool, save HAR file:

Download HAR file by clicking Export HAR file button.

For Chrome:

<img width="710" alt="image" src="https://github.com/user-attachments/assets/d96f353d-e9fd-48c1-b5be-90fe0a7783b2" />

For Edge:

<img width="757" height="193" alt="image" src="https://github.com/user-attachments/assets/c7ce9af9-8b6b-47c5-b7be-9e1df345823f" />

12. Share logs and HAR file to us. If you are collecting logs for **multiple tabs**, do 10-12 for every Chrome developer tool windows.
