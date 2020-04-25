# Notes
Right new we have 5 branches that is belong to us:
1. `rk-unsw` (obsolete)
2. `rciti1`
3. `rciti2`
4. `rciti3`
5. `rciti4`

`rk-unsw` is obsoleted. Now we only work on `rciti1` to `rciti4`.

All 4 branches are identical except user registration metadata which is embeded in `www/intro.js`.

This helps us track 4 type of participants.

# Before we begin
We need the following tools:
1. Android Studio with preinstalled Android Virtual Device (AVD)
2. `docker`
3. `node`
4. `nvm`
5. `bower`

# Take notes
Please take note on your workstation's IP Address:

This example use `192.168.1.42`.

# Setting up our environment
For quick debugging setup guide following instructions:
1. Install dependencies
   ```bash
   git clone git@github.com:asiripanich/e-mission-phone.git
   git checkout rciti1
   nvm use
   ./bin/configure_xml_and_json.js serve
   npm i
   bower i
   ```
2. Now we create the `www/json/connectionConfig.json` like so

   **Do not forget** to change the IP Address to yours.

   Our IP Address is `192.168.1.42`
   ```json
   {
     "connectUrl": "http://192.168.1.42:8080",
     "android": {
         "auth": {
             "method": "dummy-dev",
             "clientID": "ignored"
         }
     },
     "ios": {
         "auth": {
             "method": "dummy-dev",
             "clientID": "ignored"
         }
     }
   }
   ```

3. Final touch
   ```bash
   npm run setup-serve
   ```

4. Start the `e-mission-phone` server
   ```bash
   npm run serve
   ```

# Start MongoDB
Execute the following command to run MongoDB with Docker
```bash
docker run -d \
  -p 27018:27017 \
  --restart=always \
  --network=ems \
  --name ems-mongo \
  --mount source=ems-mongo_data,target=/data/db \
  mongo:latest \
  --bind_ip_all
```
Notes:
1. This will map mongodb to `mongodb://127.0.0.1:27018`. If you wanted to use `27017` simply change `line 2` to `-p 27017:27017`.
2. MongoDB data will persist on Docker volume named `ems-mongo_data`
3. To stop the MongoDB run `docker stop ems-mongo`
4. To cleanup
   ```bash
   docker rm -f ems-mongo
   docker volume rm ems-mongo_data
   docker rmi mongo:latest
   ```

# Start e-misson-server
Before we can start our server, we need 3 files:
1. `db.conf`
   ```json
   {
     "timeseries": {
       "url": "ems-mongo"
     }
   }
   ```
2. `webserver.conf`
   ```json
   {
     "paths" : {
       "static_path" : "webapp/www/",
       "python_path" : "main",
       "log_base_dir" : ".",
       "log_file" : "debug.log"
     },
     "__comment" : "Fill this in for the production server. port will almost certainly be 80 or 443. For iOS, using localhost allows you to test without an internet connection. For AWS and android, make sure that the host 0.0.0.0, localhost does not seem to work",
     "server" : {
       "host" : "0.0.0.0",
       "port" : "8080",
       "__comment": "1 hour = 60 min = 60 * 60 sec",
       "timeout" : "3600",
       "auth": "skip"
     }
   }
   ```
3. `seed_model.json`

   Consult the author of https://github.com/e-mission/e-mission-docs for `seed_mode.json`

Put all files in the current working directory then execute the following command to run `e-mission-server` with Docker
```bash
docker run -d \
  -p 8080:8080 \
  --name=ems-server \
  --network=ems \
  --mount type=bind,source="$(pwd)"/db.conf,target=/usr/src/app/conf/storage/db.conf,readonly \
  --mount type=bind,source="$(pwd)"/webserver.conf,target=/usr/src/app/conf/net/api/webserver.conf,readonly \
  --mount type=bind,source="$(pwd)"/seed_model.json,target=/usr/src/app/seed_model.json,readonly \
  atton16/e-mission-server:latest
```
Notes:
1. we use pre-built `atton16/e-mission-server:latest` image.
2. Cleanup
   ```bash
   docker rm -f ems-server
   docker rmi atton16/e-mission-server:latest
   ```

# Setup our Android Virtual Device (AVD)
1. Start your AVD from Android Studio
2. Download `e-mission-devapp` `.apk` from this following link:

   https://github.com/e-mission/e-mission-devapp/releases
3. Drag the downloaded `.apk` to your AVD Homescreen.
   
   This will install the app.

# Running the app

1. Start the `em-devapp` app
2. Set url to `192.168.1.42:3000`
3. Connect

# Debugging
1. You can checkout the `e-mission-phone` log for debugging.
2. You can also attach Chrome Inspector to the app as well for detail debugging.
   1. `adb start-server`
   2. Open Chrome
   3. Type in `chrome://inspect`
   4. You should see `e-mission developer app` show up
   5. Click `inspect`