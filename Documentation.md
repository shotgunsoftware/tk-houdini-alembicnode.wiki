The Houdini Alembic Node App provides a custom Shotgun Alembic Output node which makes it easy to standardise the location where alembic files are output.  It can be configured for each environment.

# General Use

In order to use the Shotgun Alembic Output, save your script as a Toolkit work file first and then create a new node via the Shotgun menu in Houdini. This will create a node which looks similar to a normal alembic output node:

<center>
![Alembic Node](images/write_node_creation.png) 
</center>

Rather than entering a path by hand, you just specify which configuration to use and the Toolkit will compute the rest of the path automatically. You can see the computed path in the UI. The location where the renders are written to depends on the Toolkit configuration.

The output alembic files will be versioned and the version number will always follow the current nuke script version which will be incremented automatically when you publish using Multi Publish.

