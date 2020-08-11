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
This is a Command Line Interface for the pipeline, mostly used in production (but can be used from a QScend API IP-allowed terminal). The available commands can be 

### `stat_dashboard_pipeline`