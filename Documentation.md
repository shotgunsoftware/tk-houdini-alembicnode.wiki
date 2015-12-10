The Houdini Alembic Node App provides a custom Shotgun Alembic Output node which makes it easy to standardise the location where alembic files are output.  It can be configured for each environment.

# General Use

In order to use the Shotgun Alembic Output, save your script as a Toolkit work file first and then create a new node via the TAB menu in Houdini. This will create a node which looks similar to a normal Alembic output node:

<center>
![Alembic Node](images/create_node.png) 
</center>

The node can be configured with multiple output profiles, each using a different template path for where the alembic cache should be written to disk. 

<center>
![Alembic Node](images/output_profile.png) 
</center>

Rather than entering a path by hand, you just specify which output profile to use and the node will compute the rest of the path automatically. You can see the computed path in the UI. 

<center>
![Alembic Node](images/computed_path.png) 
</center>

The output alembic files will be versioned and the version number will always follow the current Houdini scene file version which will be incremented automatically when you publish using Multi Publish.

