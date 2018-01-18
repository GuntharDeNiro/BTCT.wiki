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

***

#### Binance: fetchMyTrades { code: -1021, msg: 'Timestamp for this request was 1000ms ahead of the server\'s time.' } ####

**Common Solution:**

- Check if your systems clock is correct.

***

#### TypeError: Cannot read property 'askprice' of undefined ####


**Common Solution:**

- Check if all of the pairs in your setup actually exist on your exchange, and that you've properly entered them to Gunbot.


------

#### WARNING: we couldnt get a BOUGHT PRICE for [pair]

This is not an error, but a notification that Gunbot could not retrieve the bought price from the exchange. This usually happens when the last buy order for a pair was over 30 days ago. Sell orders will not be placed until you manually enter the bought price as an override.

**Solution:**

- Add the `BOUGHT_PRICE` as an override for your pair. Can be done over the GUI on the edit setup page, or manually in config.js when you don't use the GUI.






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
- For Mac: make sure that you've started gunthy-gui-macos from a terminal window, and not by using the "open with: terminal" option in the context menu.

***

#### No new log entries are shown on the dashboard, instead an `Empty logs` message appears #### 

**Common solution:**

- Remove or rename `err.log` 
- For Mac: make sure that you've started gunthy-gui-macos from a terminal window, and not by using the "open with: terminal" option in the context menu.






