Copy the content of inkscape folder into your inkscape extension folder (perhaps `c:\Program Files\Inkscape\share\extensions`)

And restart inkscape.

After that, open the extension.

![image](https://user-images.githubusercontent.com/11457832/51594765-c45b1580-1f27-11e9-9e5d-90abb680a6c9.png)


Port is the port of the karyacnc chrome apps. You can change the port on karya cnc on Machine settings.
![image](https://user-images.githubusercontent.com/11457832/51594672-91188680-1f27-11e9-9ec2-5a88a0e2dc3b.png)


The plugin will try detect inside and outside path so karyacnc will do correct offset. There is 2 way

![image](https://user-images.githubusercontent.com/11457832/51612871-e3bc6780-1f54-11e9-8779-0b8f96d1b169.png)

Top image show, we can change any path color to yellow, then the plugin will set it as inside. Other color are always outside.
Bottom image, plugin will detect inner sub path and set it as inside.

In the future may change, i have idea about using stroke color coding to set the cnc feedrate multiplier. Or perhaps blue fill color indicate as pocket, etc.

