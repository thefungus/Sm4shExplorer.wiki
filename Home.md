# Sm4shExplorer wiki for changes in 0.07.4
### Keyboard shortcuts
- **F5** to refresh treeview
- **Ctrl+B** to build
- **Ctrl+Shift+B** to build (no packaging)
- **Ctrl+R** to Send to SD card/USB the build
- **Ctrl+D** to Send to SD card/USB the unpackaged build

### Including files with stage folders to prevent crashes
It is required that you include all of the externally-patched files of a stage folder that has them in your build if you are modifying that stage. To retrieve these files, simply extract them through Sm4shExplorer, and then add them in as a mod file (they don't need to actually be modified).
- stage\end\MarioMaker_f
  - \render\refection_cubemap.nut

- stage\end\Wily
  - \animation\dyr_light_tenmetu_set\dyr_light_tenmetu_set.omo
  - \model\dyr_light_tenmetu_set\model.mta
  - \model\dyr_light_tenmetu_set\model.nud

- stage\melee\Angeland
  - \param\Angeland_00.lvd

- stage\melee\Wily
  - \animation\dyr_light_tenmetu_set\dyr_light_tenmetu_set.omo
  - \model\dyr_light_tenmetu_set\model.mta
  - \model\dyr_light_tenmetu_set\model.nud

- stage\melee\XHalberd
  - \param\XHalberd_00.lvd

- stage\melee\XStadium
  - \model\stc_Koori_gr_set\model.nud
  - \model\stc_Koori_gr_set\model.xmb

- stage\other\Homerun_f
  - \render\light_set_param.bin

### Using partition ignoring
A new feature of this fork is the option to ignore regional partitions of your choosing. This allows you to skip rebuilding the files for languages you are not using, which can be a large time-save if you're repeatedly making small builds (like to test a mod you're creating).

For example, if you are playing on a European copy of Smash, but you play in English, you could save good time with building by ignoring all of the other languages, like French or German.

By default, Sm4shExplorer does not ignore any partitions and will load and use all of them as normal. To ignore partitions, you need to add a section to your 'sm4shmod.xml' file called 'PartitionsToIgnore', and list each partition you don't want, as a string.

Here's how you would ignore all languages but English if you are playing the US game:
```
  <PartitionsToIgnore>
    <string>data(us_fr)</string>
    <string>data(us_sp)</string>
  </PartitionsToIgnore>
```
Here's how you would ignore all languages but English if you are playing the EU game:
```
  <PartitionsToIgnore>
    <string>data(eu_fr)</string>
    <string>data(eu_gr)</string>
    <string>data(eu_it)</string>
    <string>data(eu_ne)</string>
    <string>data(eu_po)</string>
    <string>data(eu_ru)</string>
    <string>data(eu_sp)</string>
  </PartitionsToIgnore>
```