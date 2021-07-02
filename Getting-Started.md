# Requirements
Provided code, commandline scripts and frameworks are tested for **Windows 10 64-bit**. <br>Earlier versions were also tested for Linux Mint 19.2 (Tina).

DQ-MeeRKat is a Java maven project and in order to build the sources you need the following requirements:

* Java JDK 1.8 or higher
* Maven 3.1.0
* GIT

The project is known to work with Eclipse and IntelliJ (see [Notes for IntelliJ](https://github.com/lisehr/dq-meerkat/wiki/Notes-for-IntelliJ)).

# External Prerequisites
To facilitate an easy start with DQ-MeeRKat and no version conflicts, we provide the files for the required external tools (Grafana and InfluxDB) within the GitHub project.

## InfluxDB *(required)* 

We used InfluxDB to store the CDQM time series data. Since the Java API was not working by the time of the creation, we used the InfluxDB browser version. DQ-MeeRKat does not offer an embedded mode (like Derby or GraphDB), but runs InfluxDB outside the Java runtime to persist CDQM results over time.

Run on Linux:<br>
`startInflux.sh` (for starting InfluxDB server)<br>
`startInfluxConsole.sh` (for querying InfluxDB using the console)

Run on Windows:<br>
`InfluxDB\influxdb-1.8.5-1_windows\influxd.exe`

## Grafana *(required)*
Grafana is a browser-based dashboard for visualization. After the start, a browser window is opened with the dashboard URL (http://localhost:3000 by default).

Run on Linux:<br>
`startGrafana.sh`

Run on Windows:<br>
`Grafana\grafana-7.5.5_windows\bin\grafana-server.exe`

***Tip:** <br>In order to simplify the starting of the two required external tools (Grafana and InfluxDB), we provide a batch file `startWinEnv.bat` for Windows 10 and a shell script `startLinuxEnv.sh` for Linux Mint (Tina).*

## GraphDB *(optional)*

The usage of GraphDB is optional, since embedded version can be used too; this is only for managing the repositories with a GUI and visualize them).

You can get GraphDB for installation at https://www.ontotext.com/products/graphdb/graphdb-free/

Run on Windows:
`GraphDB\GraphDB_Free-9.0.0.exe`

OpenGraphDB Server and Workbench in browser:<br>
http://localhost:7200/

Quick start guide for further usage:<br>
http://graphdb.ontotext.com/free/quick-start-guide.html

Open Demo Dashboard:<br>
Setup - Create new repository:<br>
* Repository ID: DQM
* Repository title: DQ-MeeRKat-repo
* Storage folder: <local-path-to-repo>\kg-repo\repositories\kg-repo\storage
* Leave default settings for remaining options
Restart GraphDB and explore graph via Explore - Graphs overview.

# Next stepse
You have now set up DQ-MeeRKat and the additional required or optional tools.

As a next step you can:
* run the Streaming Demo
* Connect Data Sources using the DSD Conncetors
