# How to Extract the Files:
1. Extract the RE Tool archive to a folder where you can easily find it. Delete the file `re2_pak_names_release.list` and replace it with `dmc5_pak_names_release.list`
2. Right click `extract-pak.bat` and select the `Open With` option. From there, select Notepad.
3. By default, the third line should read `.\REtool.exe -h re2_pak_names_release.list -x -skipUnknowns %1`. Change the `re2_pak_names_release.list` to `dmc5_pak_names_release.list`. Save the file.
4. Locate the directory where DMC5 is installed. 
> * If you use Steam, you can do so by navigating to your library, right clicking DMC5, selecting `Properties`, navigating to `Local Files`, and clicking the `Browse...` button.
5. Drag and drop `re_chunk_000.pak` from your DMC5 install folder to `extract-pak.bat` in your folder with RE Tool. From there, wait for all the files to finish extracting. There will be a message at the end of the command line window stating it is done. A folder called `re_chunk_000` will be created in the RE Tool directory with the extracted files.
> * This will extract around 30 gigabytes of data from the pak. Be sure to have enough space on your drive to extract these files.

> * If you wish to extract the files for the Vergil DLC, drag and drop `re_chunk_000.pak.patch.005.pak` onto `extract-pak.bat`. This will create a folder of extracted assets called `re_chunk_000.pak.patch_005`. To replace the old files with the updated files, cut the `natives` folder from the `re_chunk_000.pak.patch_005` and paste it into the `re_chunk_000` folder.


