# Troubleshooting

When you run Gunbot using the official GUI, the logs are saved as `out.log` in the Gunbot folder, error messages are saved in `err.log`. Always use these when evaluating your issues.

For all common solutions it is strongly recommended to stop running your bot first!

> **Contents:**
>
> 1. [Gunbot issues](#common-gunbot-issues)
> 2. [GUI related issues](#common-gunthy-gui-related-issues)


## Common Gunbot issues


#### INVALID LICENSE FOR -exchange-!!! Please contact Gunthar! #### 

**Common solution:**

- Double check if your API and secret are correct and do not start or end with a blank space.
- If the problem persists: contact [@Exquitas](https://t.me/exquitas), [@Narkotix](https://t.me/narkotix) or Gunthar.
  ​
***

#### **Continuous messages about loading exchanges and configs** ####

**Common solution:**

- Check the syntax of your trading pairs. Pair syntax is case sensitive.

***

#### Continuous heartbeat messages  ####

Heartbeat messages occur when Gunbot cannot retrieve data from Gunbot data servers or from the exchanges.

**Common solutions:**

- Make sure you run the latest stable release, including the latest config.js or GUI
- Add rules to your local firewall to accept incoming and outgoing traffic on port 5000, or ports needed by third party tools
- Check your API key and secret, especially for blank spaces
- Verify your internet connectivity
- Change `PERIOD` to a supported period that's available on the charts of your exchange
- Check for abnormalities in your config.js file (when not using the GUI). Even a missing `"` will cause errors.



## Common Gunthy GUI related issues


#### Console screen flashes repeatedly after starting a setup. Gunbot does not start running. ####

Often accompanied by the following error message: **`Error: read ECONNRESET`**

This happens when Gunbot cannot be started correctly.

**Common solution:**

- Add rules to your local firewall to accept incoming and outgoing traffic on port 5000.
- When you run multiple instances: make sure to set the ws port different for each instance.

***

#### After starting a setup, following error shows: `Error: bind EADDRINUSE null:5000` ####

**Common solution:**

- Make sure to close every other process blocking port 5000 (or any other port mentioned in the error). Often this is a process called gunthy, still running as a system process. Reboot if you are unsure if you managed to close it.

***

#### Setups won't start. No error message is registered. ####

**Common solution for Linux/Mac:**

- Verify that both the gunthy and gunthy-gui executables are allowed to be executed by your current user
- Remove or rename `err.log` and `out.log`.
  
***
  
#### No new log entries are shown on the dashboard, instead an `Empty logs` message appears #### 

**Common solution:**

- Remove or rename `err.log` 






