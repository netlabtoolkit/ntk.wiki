The image you use for the Galileo must have a fairly recent version of node. We recommend following these instructions:

https://software.intel.com/en-us/node/530415

Run the "npm run build" from your desktop/laptop:
```
npm run build
```

If you have run the server locally previously, delete the "node_modules" directory in the "server" directory as you will have to run "npm install" on the Galileo anyway.

Copy the "server" directory over to your Galileo.

```
scp -r ./server root@your.galileo.ip.address:~/
```

Login to your Galileo and make sure it is connected to the internet.

Update the time by running this on the Galileo: 
```
rdate time.nist.gov
 ```
This is so you can securely access the npm database. Run "date" to make sure that the date is correct.
```
date
```

Change into the server directory you copied over and run "npm install":
```
cd ~/server
npm install
```