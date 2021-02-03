After completing [[Initial Raspberry Pi Setup]] or otherwise getting access to a working RPi, you should clone this repo there to continue, then cd into the [setup](/tyrken/heatmon/setup/) folder and run the `setup.sh` script:

```bash
# Install & setup git (skip if you've already done some of this)
sudo apt update
sudo apt install -y git
git config --global user.name "Your Name"
git config --global user.email "youremail@somedomain.com"

# Clone the repo
git clone https://github.com/tyrken/heatmon.git

# Run the main setup script - this is automated and can take a long time
cd heatmon/setup
./setup.sh
# ... hopefully it will eventually display "Finished."
```
