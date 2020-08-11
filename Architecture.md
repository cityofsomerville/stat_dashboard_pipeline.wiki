The code is organized to python module [best practices](https://docs.python-guide.org/writing/structure/).

The pipeline queries three endpoints:
 - Google Analytics
 - QScend
 - Citizenserve.  

Google Analytics and QScend are standard REST endpoints, while Citizenserve is an FTP endpoint with a collection of dated csv files stored in a shared directory. The pipeline runs queries against the endpoints (or downloads the data files), cleans and organizes the data into Socrata friendly shapes, and uploads the data to the public Socrata data endpoints.

## Organization
### `/config`
Many outside changes (such as Socrata Data store locations, passwords, or QScend data categories) are tracked here. If there is a change to a permit category, a status code, or a qscend category this is the simplest place to make changes. 
Remember to [validate any new JSON](https://jsonformatter.curiousconcept.com/) before committing to master.

### `/bin`
This is a Command Line Interface for the pipeline, mostly used in production (but can be used from a QScend API IP-allowed terminal). The available commands are:
 - `stat_pipeline` For a normal pipeline run
 - `stat_pipeline -i` One-off queries that dump to CSV files for upload to the Somerville Socrata instance via the Socrata UI. 
 - `stat_pipeline -m` To run a (long) historical data dump to the QScend Data Endpoints

### `/stat_dashboard_pipeline`
This is the main python codebase for the pipeline.  
#### `/`:
The primary entrance script (called by `/bin/stat_pipeline`) is `__init__.py`.  
This root class inherits the methods from `/stat_dashboard_pipeline/config.py` to store authentication and endpoint variables, and instantiates the child classes for the four API client classes.
#### `/clients`
This contains the classes for the four data endpoints with some commonly used methods. These classes are all parents to the corresponding classes in the `/pipeline` directory, and so are accessible from the corresponding classes in that directory, with the exception of `socrata_client.py`, as it is not a data source.
