Welcome to the LeafletCanvas wiki!

App Demo can be found at https://posoco.github.io/LeafletCanvas/

This app is a web page get data from a http eDNA server and update the voltage contour in realtime
All the setup should be done in a PC that has eDNA client in it

## App Structure
```
   eDNA C# API =======> eDNA Http Server ======> Voltage Contour Web App
```
So make this app work, we need to 
1. create a server that responds with eDNA point data values
2. configure the points in the web app for which we want the voltage contour

## For creating a http eDNA server
1. Download the zip at https://github.com/POSOCO/eDNAWebAPI-IIS-publish/archive/master.zip and extract it
2. Download IIS Express exe file at https://www.microsoft.com/en-us/download/details.aspx?id=48264 
3. Install IIS Express
4. Goto IIS Express installation folder -------- _C:\Program Files(x86)\IIS Express_
5. press 'shift+right_click' and click _open command window here_
6. Run the following command --- ```iisexpress /path:C:\Users\Nagasudhir\Desktop\eDNAWebAPI-IIS-publish\ /port:62448```
7. Now we started a server from the server code located at C:\Users\Nagasudhir\Desktop\eDNAWebAPI-IIS-publish\

## Configure the app voltage points
1. Download the web app code at https://github.com/POSOCO/LeafletCanvas/archive/gh-pages.zip and extract it
2. Open ```sources.js``` file. This has all the point configuration
   The content of the file will be 
   ``` javascript
   var sources = [
   [21.6,71.21,1,"WRLDCMP.SCADA1.A0048293",400,"AMRELI 400kV SUBSTATION, Gujrat, SUBSTN.AMRL_JTG.BUS.4B1.MES1.KVRY","OK"],
   ...
   ...
   ]
   ```
   The arrays as shown above are of the form 
   ```
   [
   [latitude, longitude, 1, "eDNA_Point_Address", base_voltage_level, description],
   ...
   ...
   ]
   ```
3. Modify the SCADA points according to the requirement and save the file
4. Open _index.html_ and press the START_REAL_FETCHING button in the webpage
5. Cheers :thumbsup: :metal: :boom: :sparkles: :dizzy:

## Developer Notes
1. After the sources array is initialized, the bus reactors in and out values needed to be coupled to the sources array.       
   Hence we add 2 new attributes to each element of sources array called br_in, br_out after initialization which makes    
   sources array elements as
   ``` javascript
   [latitude, longitude, 1, "eDNA_Point_Address", base_voltage_level, description, br_in, br_out]
   ```
   These new attributes will also help in displaying voltage values along with bus reactor info

## Notes
1. use ``` git rm --cached <file> ``` to remove untracked files already present in index
