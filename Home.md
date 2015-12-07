**# LMX Compilation and Usage**

**## LMX Compilation:**    
1. Download the latest lmx installer from LMX site.    
2. Start installation.    
3. When prompted to Use the existing Security Config or to create a new Security config, select option 'Y'to select existing Security Config file.    
4. Follow the instructions to select the Security config from file system.    
5. When prompted to Download/Activate the LMX through Internet, select option 'n'.    
6. When prompted to use the local license file to activate the LMX software, select option 'Y'.    
7. Follow the instructions to select the license file (.lic) from file system.    
8. When prompted to compile the libraries, select option 'Y'.    

**## LMX Usage:**  
Steps below describe the way LMX to be used after it has compiled successfully.  
1. Once the compilation is done, we can see below listed binaries created under <installation_folder>/<platform>  
*       liblmxclient.a
*       liblmx.so
*       liblmxvendor.so
*       lmxresetsystemclock
*       lmxresettrial
*       xmllicgen  
2. Use the liblmxclient.a in other projects to enable LMX functionalities.  
3. Using xmllicgen generate a license.lic file to be shipped with the project that require LMX capabilites.  
`    ./xmllicgen license.xml`
     license.xml - Input xml that will be used to generate the license.lic file.
