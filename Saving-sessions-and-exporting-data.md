***

* [Working with sessions](Saving-sessions-and-exporting-data#working-with-sessions)
* [Exporting data](Saving-sessions-and-exporting-data#exporting-data)

***

## Working with sessions
This section describes how you can save a session, open a previous session, and manage your saved sessions.

### Saving a session
After working with CellMaps users can download the session in JSON format just selecting **_Save session_** from the **_File_** menu. Users will be asked to give a name to the file and a location. Sessions will store any network, attributes, background images and configurations (colors, mappings, etc.) created during the session. Sessions can be saved without the need to be logged in.

![Save session](images/save_session.png)

### Restoring a session
To load a previous session go to **_File > Open session..._** and select a previously stored session in JSON format.

![Open session](images/open_session.png)

### Saving sessions on the server
Logged users will be able to store CellMaps sessions in our servers without needing to download and upload them. To store a session in our servers just go to **_File > Manage sessions..._**. Give a name to the session and click **_Add session_**. A new entry will appear in the list of Saved sessions.

![Open session](images/manage_sessions.png)

To load an old session just select the desired session from the list of Saved sessions and click **_Load session_**.

![Load session](images/load_session.png)

The same way users can delete sessions.

## Exporting data

CellMaps allow the user to export network-related data in several formats. By going to **_File > Export_**, users can chose between the following formats:
* **_Network as SIF_**: A file containing the interactions of the current network in [[SIF format]]. This file does not include attributes and user configurations, to download this information go to [[Saving a session | Saving-sessions-and-exporting-data#working-with-sessions#saving_a_session]]
* **_Network as SVG_**: An image of the current network viewer in [SVG format](http://en.wikipedia.org/wiki/Scalable_Vector_Graphics)
* **_Node attributes as file_**: A tabular file containing the uploaded and downloaded attributes for the nodes in the current network. The first column in the file indicates the node identifier and the rest of the columns correspond to the used node attributes.
* **_Edge attributes as file_**: A tabular file containing the uploaded and downloaded attributes for the edges (or connections) in the current network. The first column in the file indicates the edge identifier (generally, nodeA_interactionType_nodeB, e.g: BRCA2_pp_BCL2) and the rest of the columns correspond to the used edge attributes.

![Export](images/export.png)