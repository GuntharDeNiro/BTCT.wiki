# Troubleshooting

When you run Gunbot using the official GUI, the logs are saved as `out.log` in the Gunbot folder, error messages are saved as `err.log`. Always use these when evaluating your issues.



## Common Gunthy GUI related issues

- **Console screen flashes repeatedly after starting a setup. Gunbot does not start running.**

  Often accompanied by the following error message: **`Error: read ECONNRESET`**

  This happens when Gunbot cannot be started correctly.

  Common solution:

  - Add rules to your local firewall to accept incoming and outgoing traffic on port 5000.
  - When you run multiple instances: make sure to set the ws port different for each instance.

  ​


- **After starting a setup, following error shows: `Error: bind EADDRINUSE null:5000`**

  Common solution:

  - Make sure to close every other process blocking port 5000 (or any other port mentioned in the error). Often this is a process called gunthy, still running as a system process. Reboot if you are unsure if you managed to close it.

    ​


- **Setups won't start. No error message is registered.**

  Common solution for Linux/Mac:

  - Verify that both the gunthy and gunthy-gui executables are allowed to be executed by your current user. 
  - Remove `err.log` and `out.log`

  ​

## Common Gunbot issues

- **INVALID LICENSE FOR BITTREX!!! Please contact Gunthar!**

  Common solutions:

  - Double check if your API and secret are correct and do not start or end with a blank space.
  - If the problem persists: contact @Exquitas, @Narkotix or Gunthar.

  ​


- **Continuous messages about loading exchanges and configs**

  Common solutions:

  - Check the syntax of your trading pairs. Pair syntax is case sensitive.







