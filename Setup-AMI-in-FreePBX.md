# How to set up a Asterisk Manager user in FreePBX.

For the integration to connect to your FreePBX server, you need to setup a **AMI user**.

1. Go to **Settings** > **Asterisk Manager Users**.
2. Add a manager.
3. Set a **name** and **secret**.
4. Set **deny** and **permit** based on your network.
5. Make sure all permissions are set to **Yes**.
6. Click Submit, and apply changes.

### Troubleshooting

You may need to manually comment out the deny rule in `manager.conf` and restart.