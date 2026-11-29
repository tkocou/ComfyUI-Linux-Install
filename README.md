# ComfyUI-linux-Install
A simple script to make installing ComfyUI node based AI in Linux easier.

Step 1) download the **comfy-webui.sh** file to your home directory.

Step 2) Open a terminal window and execute the next 2 commands.

**chmod +x comfy-webui.sh**  <<-- set the executable permission

**./comfy-webui.sh**  <<--  execute the script

Step 3) Connect to ComfyUI using the localhost:8188

Step 4) When ready to shutdown the ComfyUI server, execute a Control-C in the terminal window. Then close the browser window.

Step 5) In the future, anytime you wish to start the ComfyUI server: In terminal window opened to your home directory, simply run **./comfy-webui.sh**.

ComfyUI Github Repository: https://github.com/comfyanonymous/ComfyUI

By using the **comfy-webui.sh** CLI script to start the ComfyUI AI, your copy of ComfyUI will be automatically
updated to the latest version of ComfyUI.

Older non-SDXL models can still be used. Copy those models into the _ComfyUI/models/checkpoints_ directory.
And the older VAEs as well, placing those into the _ComfyUI/models/vae_ directory.
