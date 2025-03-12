# Introduction

Here's a collection of playbooks when you meet with errors

# LAN-XI monitor no data

Alerts should ring

1. ping the module for it's state

    ```bash
    curl -s http://<IP>/rest/rec/module/info | jq '.moduleState'
    RecorderStreaming | Idle
    ```

2. You can reboot the module using the follwoing

   ```bash
   curl -X PUT http://<IP>/rest/rec/reboot
   ```