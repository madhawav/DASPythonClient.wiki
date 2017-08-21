Welcome to **DAS Python Client** wiki.

_WSO2 Data Analytics Server (WSO2 DAS)_ is an Enterprise Grade Open Source Data Analytics Solution developed by _WSO2 Inc_. _DAS Python Client_ is a Python Client on REST API exposed by _WSO2 Data Analytics Server 4.0_. This API covers _Event  Simulator_ and _Siddhi App Management_ functions of _WSO2 DAS Analytics Server 4.0_.

The Python Client is compatible with _WSO2 Data Analytics Server_ version _4.0.0-SNAPSHOT_ which is available [here](https://github.com/wso2/product-das/tree/das-4) as an in development unreleased product.

*Note: This API is __work in progress__, as a project for Google Summer of Code 2017 Program.*

# Content
* Introduction (this page)
* [Installation Guide](Installation-Guide)
* [Siddhi App Management using Python Client](Siddhi-App-Management)
* [Using Event Simulator](Event-Simulator)

# Quick Demo
The following is a demo code on Siddhi App Management. This code retrieves the list of Siddhi Apps published in WSO2 DAS 4.0.

**Step 1** - Download, Compile and Run WSO2 DAS 4.0.
 - Clone WSO2 DAS 4.0 from [Github Repository](https://github.com/wso2/product-das).
 - Compile the code via Maven (`mvn install` from source root).
 - Extract `product-das/modules/distribution/target/wso2das-4.0.0-SNAPSHOT.zip` to a suitable location (say `DAS_HOME`).
 - Navigate to `DAS_Home/bin/` and run `sh worker.sh`.

**Step 2** - Load Python Imports.
```python
from DAS4PythonAPI.DAS4PythonClient import DAS4PythonClient
```
**Step 3** - Connect to WSO2 DAS 4.0 via REST API and obtain SiddhiApp Management Client.
```python
dasPythonClient = DAS4PythonClient('http://localhost:9090')
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()
```
**Step 4** - Obtain list of Siddhi Apps published in WSO2 DAS.
```python
print(siddhiAppManagementClient.listSiddhiApps())
```
**Receive Outputs**
```log
['TestSiddhiApp']
```
**Cleanup** - Stop WSO2 DAS 4.0 by sending Ctrl+C to terminal window running worker.sh. This would do a graceful shutdown.

# Installation
*DAS Python Client* can be installed as a Python Library from Source Code. No binary releases are available as of now.

Refer [Installation Guide](Installation-Guide) for installation prerequisites and other details. Using the following PIP command, it is possible to directly install *DAS Python Client API* from online GitHub Repository.
## Installing DAS Python Client
```
pip install git+https://github.com/madhawav/DASPythonClient.git
```
