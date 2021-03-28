# Incompact3d Reader
This repository contains two readers for [Incompact3d](https://www.incompact3d.com/) simulation data. They are:
1. Incompact3dReader - For instantaneous field data visualization 
2. Incompact3dStatisticsReader - For visualizing the statistics fields

## Loading the Incompact3dReader
* Download `Incompact3dReader.py` file from the repository
* Open ParaView. Select  **Tools** > **Manage Plugins...**
<img src="https://user-images.githubusercontent.com/1124470/112692431-d540a200-8e76-11eb-8345-f5b96b345208.png" width="900">

* Select **Load New** and open the downloaded python file

![ParaView_2](https://user-images.githubusercontent.com/1124470/112692476-eab5cc00-8e76-11eb-93ea-d63e2edb3231.png)


![ParaView_3](https://user-images.githubusercontent.com/1124470/112692478-ec7f8f80-8e76-11eb-9c53-2f8190221988.png)

* The plugin is loaded and you can enable **Auto Load** under the plugin name if you want it available for all your future sessions.

![ParaView_4](https://user-images.githubusercontent.com/1124470/112692486-eee1e980-8e76-11eb-9fa8-86fe86556aff.png)

* On successful loading of the plugin, if you select **File** > **Open**, you will see that the Incompact3d configuration files (*.i3d) are listed as a recognized file format. 

![ParaView_5](https://user-images.githubusercontent.com/1124470/112692493-f2757080-8e76-11eb-9e2e-1eef99f5e0a7.png)

## Using the Incompact3dReader to read instantaneous data files
* The reader assumes that the Incompact3d simulation was carried out in a chosen directory (say `SimulationDir`) where the *.i3d file is present. Additionally, the following structure should be followed:
    1. **`SimulationDir/data`** contains the instantaneous data files
    2. If a stretched grid is used in the simulation, the generated `yp.dat` file is kept in the `SimulationDir`
These will be streamlined in the future as the reader matures in development. 

* All the simulation details are read in from the *.i3d configuration file. The user should open the *.i3d file with **File** > **Open**, like below:

![ParaView_6](https://user-images.githubusercontent.com/1124470/112692496-f43f3400-8e76-11eb-8738-723db89a3ed3.png)


* Once the configuration file *.i3d is chosen, the user has to provide the following further options in the **Properties** panel (see image below):
    1. First file ID - The first file to be read. For example, if the first data of interest is written as `ux00015`,`uy00015`,etc., then enter **15** here.
    2. Number of files - Total number of file instants to read. For example, to read all the instants 15-20, then enter **6** here.
    3. Leading zeros used to fill in the filenames. For example, if the data files are stored as `ux00015`,`ux00016`,etc., then enter **5** here.
    4. Select whether the data is written in double precision. Single precision is the default. Check the compilation flags `-DSAVE_SINGLE` and `-DDOUBLE_PREC` in the Incompact3d `Makefile`.
    5. Select whether the scalars are to be read in, if available. Note that the number of scalars is taken from the configuration file. 

![ParaView_7](https://user-images.githubusercontent.com/1124470/112760483-09d76980-8fef-11eb-89af-61ab9ac7750f.png)

* Upon clicking **Apply**, the datasets are loaded to ParaView pipeline and ready for post-processing. 
![ParaView_8](https://user-images.githubusercontent.com/1124470/112760614-997d1800-8fef-11eb-95ce-fab5e0983ac4.png)

* The data is loaded as Rectilinear Grid dataset, as can be seen from the Information panel. If more than one time instant is chosen to be read, they can be accessed in **Time** frame toolbar as shown below. 
![ParaView_9](https://user-images.githubusercontent.com/1124470/112692510-f99c7e80-8e76-11eb-8f7f-1d838d6cec9a.png)

# Incompact3d Statistics Data Reader
The steps to install the Incompact3d Statistics Data Reader is similar to the Incompact3dReader.
* Download the `Incompact3dStatisticsReader.py` file from the repository and load it as a plugin as above. 
* This reader also uses the same *.i3d configuration file to read the parameters. So, upon loading both the plugins and selecting the *.i3d file in **File** > **Open**, you will see the following option to choose the reader:
![ParaView_11](https://user-images.githubusercontent.com/1124470/112760774-13150600-8ff0-11eb-9504-42a693e975e9.png)

* If the statistics data reader is chosen, then further options should be provided as given below (see the following image):
    1. File ID - Statistics files ID to be read. For example, if the statistics files are `umean.dat00100`,`vmean.dat00100`,etc., then enter 100 here. **It is expected that these files are in the same directory as the *.i3d file.**
    2. Leading zeros used to fill in the filenames. For the above example, this would be 5.
    3. Select whether the data is written in double precision. Single precision is the default. Check the compilation flags `-DSAVE_SINGLE` and `-DDOUBLE_PREC` in the Incompact3d `Makefile`.
    4. Select whether the scalars are to be read in, if available. Note that the number of scalars is taken from the configuration file. 

![ParaView_10](https://user-images.githubusercontent.com/1124470/112760689-d2b58800-8fef-11eb-9612-d1eaa02b5f74.png)

# Current limitations / Features in development
* No support yet for coarse resolution snapshots through the parameters in the configuration file. Works as it is for 2D planes though. Just set the third direction size to 1 in the *.i3d file. (Could be introduced as an user option...)
* No parallel file reading support for large scale datasets. Need to do some benchmarking of the current method also.
* Data array selection by the user while reading. 
* Options for specifying directories of instantaneous and statistics data files. Currently hard coded to `data` and `SimulationDir`.  