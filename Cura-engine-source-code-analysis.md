NOTE: This is work-in-progress code analysis notes I wrote. It is automatically generated into markdown from Google Doc. The URL link is to [lxr](http://lxr.sourceforge.net/en/index.php) source code server at home. So you can not access the link. But once I finished my part, I will manually improve the format once for all. 

Table of Contents
=================

   * [Key Data Structure and Class of Cura Engine](#key-data-structure-and-class-of-cura-engine)
      * [Main Gluing Class](#main-gluing-class)
         * [fffProcessor](#fffprocessor)
      * [Slicer Data Class](#slicer-data-class)
         * [SliceDataStorage](#slicedatastorage)
         * [SliceVolumeStorage](#slicevolumestorage)
         * [SliceLayer](#slicelayer)
         * [SliceLayerPart](#slicelayerpart)
         * [PolygonRef](#polygonref)
         * [Polygon](#polygon)
         * [Polygons](#polygons)
      * [G Code Class](#g-code-class)
         * [GCodePlanner ***](#gcodeplanner-)
         * [GCodeExport](#gcodeexport)
         * [GCodePath](#gcodepath)
         * [GCodePathConfig](#gcodepathconfig)
   * [Entry point of Cura Engine](#entry-point-of-cura-engine)
   * [fffProcessor::processFile](#fffprocessorprocessfile)
   * [Overview of fffProcessor::processFile](#overview-of-fffprocessorprocessfile)
      * [Part I. Create SliceDataStorage key data structure](#part-i-create-slicedatastorage-key-data-structure)
      * [Part II. fffProcessor::preSetup](#part-ii-fffprocessorpresetup)
      * [Part III. fffProcessor::prepareModel](#part-iii-fffprocessorpreparemodel)
         * [Overview](#overview)
         * [Step 1.  Load STL file and optimize model (? not sure)](#step-1--load-stl-file-and-optimize-model--not-sure)
         * [Step 2. Slice object model.](#step-2-slice-object-model)
         * [Step 3. Generate support map (? not sure)](#step-3-generate-support-map--not-sure)
         * [Step 4. Generate layers part](#step-4-generate-layers-part)
      * [Part IV. fffProcessor::processSliceData](#part-iv-fffprocessorprocessslicedata)
         * [TODO - Overview:](#todo---overview)
         * [TODO - Step 1. Generate insects for each part in each layers](#todo---step-1-generate-insects-for-each-part-in-each-layers)
         * [TODO - Step 2. Ooze shield](#todo---step-2-ooze-shield)
         * [TODO - Step 3. Generate skins and sparse](#todo---step-3-generate-skins-and-sparse)
         * [TODO - Step 4. Generate skirt](#todo---step-4-generate-skirt)
         * [TODO - Step 5. Generate raft](#todo---step-5-generate-raft)
      * [Part V. fffProcessor::writeGCode](#part-v-fffprocessorwritegcode)
         * [TODO - Overview](#todo---overview-1)
         * [Key data structure](#key-data-structure)
         * [Algorithm](#algorithm)
         * [fffProcessor::addVolumeToGcode](#fffprocessoraddvolumetogcode)
         * [fffProcessor::addInfillToGcode](#fffprocessoraddinfilltogcode)
            * [GCodePlanner::addPolygonsByOptimizer](#gcodeplanneraddpolygonsbyoptimizer)
            * [GCodePlanner::addPolygon -- FINISH ME!](#gcodeplanneraddpolygon----finish-me)
         * [fffProcessor::addInsetToGcode](#fffprocessoraddinsettogcode)
         * [Infill functions](#infill-functions)
            * [generateAutomaticInfill (Infill.cpp)](#generateautomaticinfill-infillcpp)
            * [generateGridInfill (Infill.cpp)](#generategridinfill-infillcpp)
            * [generateLineInfill (Infill.cpp)](#generatelineinfill-infillcpp)
         * [[TODO] GCodePlanner::moveInsideCombBoundary](#todo-gcodeplannermoveinsidecombboundary)
         * [[TODO] GCodePlanner::writeGCode](#todo-gcodeplannerwritegcode)


# Key Data Structure and Class of Cura Engine

See

[http://192.168.2.213/lxr/source/curaengine/src/sliceDataStorage.h](http://192.168.2.213/lxr/source/curaengine/src/sliceDataStorage.h)

## Main Gluing Class

### fffProcessor

* Send feedback to GUI by socket

* Main program to provide config, slice and g code generation

## Slicer Data Class

### SliceDataStorage

  -> has a vector of SliceVolumeStorage (per each volume)

Note: the whole pipeline passed this data structure!

### SliceVolumeStorage

  -> has a vector of SliceLayer (per each layer in the volume)

### SliceLayer

  -> has a vector of SliceLayerPart (per each part in the layer)

### SliceLayerPart

```C++
0019 **class**[ SliceLayerPart](http://192.168.2.213/lxr/ident/curaengine?_i=SliceLayerPart)
0020 {
0021 **public**:
0022    [ AABB](http://192.168.2.213/lxr/ident/curaengine?_i=AABB)[ boundaryBox](http://192.168.2.213/lxr/ident/curaengine?_i=boundaryBox);
0023    [ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)[ outline](http://192.168.2.213/lxr/ident/curaengine?_i=outline);
0024    [ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)[ combBoundery](http://192.168.2.213/lxr/ident/curaengine?_i=combBoundery);
0025    [ vector](http://192.168.2.213/lxr/ident/curaengine?_i=vector)<[Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)>[ insets](http://192.168.2.213/lxr/ident/curaengine?_i=insets);
0026    [ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)[ skinOutline](http://192.168.2.213/lxr/ident/curaengine?_i=skinOutline);
0027    [ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)[ sparseOutline](http://192.168.2.213/lxr/ident/curaengine?_i=sparseOutline);
0028 };
```

### PolygonRef

=> has a pointer to  ClipperLib::Path

### Polygon

=> is sub class of PolygonRef

=> has an object of ClipperLib::Path

### Polygons

=> has an object of ClipperLib::Paths

## G Code Class

### GCodePlanner ***

* Has a GCodeExport reference

* Has a vector of GCodePath

* Has a GCodePathConfig for travel path

* Has a Comb object (?)

* Planning path for specific type, eg inner wall, outer wall, infill and etc.

* This class instructs path planning!!! You may get last position/start position.

### GCodeExport

* Generate G code

* Keep physical information such as # of extruder, current /last position of nozzle and etc

* Estimate print time

### GCodePath

* Has a GCodePathConfig pointer

* ? not sure how to define a path

### GCodePathConfig

* Specify configuration printing speed, extrusion line width and is spiralize.

```
0110 *//The GCodePathConfig is the configuration for moves/extrusion actions. This defines at which width the line is printed and at which speed.*
0111 **class**[ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)
0112 {
0113 **public**:
0114     **int**[ speed](http://192.168.2.213/lxr/ident/curaengine?_i=speed);
0115     **int**[ lineWidth](http://192.168.2.213/lxr/ident/curaengine?_i=lineWidth);
0116     **const** **char***[ name](http://192.168.2.213/lxr/ident/curaengine?_i=name);
0117     **bool**[ spiralize](http://192.168.2.213/lxr/ident/curaengine?_i=spiralize);

...
```

# Entry point of Cura Engine

[http://192.168.2.213/lxr/source/curaengine/src/main.cpp](http://192.168.2.213/lxr/source/curaengine/src/main.cpp)

main.cpp jumps to fffProcessor::processFile

# fffProcessor::processFile

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0068](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0068)

```
0068     **bool**[ processFile](http://192.168.2.213/lxr/ident/curaengine?_i=processFile)(**const**[ std](http://192.168.2.213/lxr/ident/curaengine?_i=std)::[vector](http://192.168.2.213/lxr/ident/curaengine?_i=vector)<[std](http://192.168.2.213/lxr/ident/curaengine?_i=std)::[string](http://192.168.2.213/lxr/ident/curaengine?_i=string)> &[files](http://192.168.2.213/lxr/ident/curaengine?_i=files))
0069     {
0070         **if** (![gcode](http://192.168.2.213/lxr/ident/curaengine?_i=gcode).[isOpened](http://192.168.2.213/lxr/ident/curaengine?_i=isOpened)())
0071             **return** **false**;
0072
0073        [ TimeKeeper](http://192.168.2.213/lxr/ident/curaengine?_i=TimeKeeper) timeKeeperTotal;
0074        [ SliceDataStorage](http://192.168.2.213/lxr/ident/curaengine?_i=SliceDataStorage)[ storage](http://192.168.2.213/lxr/ident/curaengine?_i=storage);
0075        [ preSetup](http://192.168.2.213/lxr/ident/curaengine?_i=preSetup)();
0076         **if** (![prepareModel](http://192.168.2.213/lxr/ident/curaengine?_i=prepareModel)([storage](http://192.168.2.213/lxr/ident/curaengine?_i=storage),[ files](http://192.168.2.213/lxr/ident/curaengine?_i=files)))
0077             **return** **false**;
0078 0079        [ processSliceData](http://192.168.2.213/lxr/ident/curaengine?_i=processSliceData)([storage](http://192.168.2.213/lxr/ident/curaengine?_i=storage));
0080        [ writeGCode](http://192.168.2.213/lxr/ident/curaengine?_i=writeGCode)([storage](http://192.168.2.213/lxr/ident/curaengine?_i=storage));
0081
082        [ cura](http://192.168.2.213/lxr/ident/curaengine?_i=cura)::[logProgress](http://192.168.2.213/lxr/ident/curaengine?_i=logProgress)("process", 1, 1);*//Report the GUI that a file has been fully processed.*
0083        [ cura](http://192.168.2.213/lxr/ident/curaengine?_i=cura)::[log](http://192.168.2.213/lxr/ident/curaengine?_i=log)("Total time elapsed %5.2fs.\n", timeKeeperTotal.[restart](http://192.168.2.213/lxr/ident/curaengine?_i=restart)());
0084        [ guiSocket](http://192.168.2.213/lxr/ident/curaengine?_i=guiSocket).[sendNr](http://192.168.2.213/lxr/ident/curaengine?_i=sendNr)([GUI_CMD_FINISH_OBJECT](http://192.168.2.213/lxr/ident/curaengine?_i=GUI_CMD_FINISH_OBJECT));
0085 086         **return** **true**;
0087     }
```

# Overview of fffProcessor::processFile

1. Create key data structure SliceDataStorage.

2. fffProcessor::preSetup -- load setting

3. fffProcessor::preparemodel -- load STL file and slice the model. Upon finishing, it generate sliced layer and parts in each layer.

4. fffProcessor::processSliceData -- extra processing, such as top/down skin

5. fffProcessor::writeGCode -- generate G code

## Part I. Create SliceDataStorage key data structure

## Part II. fffProcessor::preSetup

## Part III. fffProcessor::prepareModel

[http://localhost:9012/lxr/source/curaengine/src/fffProcessor.h#0114](http://localhost:9012/lxr/source/curaengine/src/fffProcessor.h#0114)

### Overview

1. Load STL life and optimize model

2. Slice object model.

3. Generate support map

4. Generate layers part

### Step 1.  Load STL file and optimize model (? not sure)

### Step 2. Slice object model.

Slicer class in line 190:

1. Compute number of layers, given layer height

2. Slice triangle mesh in each layer

3. Get the set of line segments in each layer, which is intersection of slicing plan and triangle mesh (if any)

4. Find the closed polygons from line segments.

[http://192.168.2.213/lxr/source/curaengine/src/slicer.cpp#0304](http://192.168.2.213/lxr/source/curaengine/src/slicer.cpp#0304)

```C++
0188         **for**(**unsigned** **int**[ volumeIdx](http://192.168.2.213/lxr/ident/curaengine?_i=volumeIdx)=0;[ volumeIdx](http://192.168.2.213/lxr/ident/curaengine?_i=volumeIdx) <[ optimizedModel](http://192.168.2.213/lxr/ident/curaengine?_i=optimizedModel)->[volumes](http://192.168.2.213/lxr/ident/curaengine?_i=volumes).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)();[ volumeIdx](http://192.168.2.213/lxr/ident/curaengine?_i=volumeIdx)++)
0189         {
0190            [ Slicer](http://192.168.2.213/lxr/ident/curaengine?_i=Slicer)*[ slicer](http://192.168.2.213/lxr/ident/curaengine?_i=slicer) = **new**[ Slicer](http://192.168.2.213/lxr/ident/curaengine?_i=Slicer)(&[optimizedModel](http://192.168.2.213/lxr/ident/curaengine?_i=optimizedModel)->[volumes](http://192.168.2.213/lxr/ident/curaengine?_i=volumes)[[volumeIdx](http://192.168.2.213/lxr/ident/curaengine?_i=volumeIdx)],[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[initialLayerThickness](http://192.168.2.213/lxr/ident/curaengine?_i=initialLayerThickness) -[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[layerThickness](http://192.168.2.213/lxr/ident/curaengine?_i=layerThickness) / 2,[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[layerThickness](http://192.168.2.213/lxr/ident/curaengine?_i=layerThickness),[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[fixHorrible](http://192.168.2.213/lxr/ident/curaengine?_i=fixHorrible) &[ FIX_HORRIBLE_KEEP_NONE_CLOSED](http://192.168.2.213/lxr/ident/curaengine?_i=FIX_HORRIBLE_KEEP_NONE_CLOSED),[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[fixHorrible](http://192.168.2.213/lxr/ident/curaengine?_i=fixHorrible) &[ FIX_HORRIBLE_EXTENSIVE_STITCHING](http://192.168.2.213/lxr/ident/curaengine?_i=FIX_HORRIBLE_EXTENSIVE_STITCHING));
0191            [ slicerList](http://192.168.2.213/lxr/ident/curaengine?_i=slicerList).[push_back](http://192.168.2.213/lxr/ident/curaengine?_i=push_back)([slicer](http://192.168.2.213/lxr/ident/curaengine?_i=slicer));
0192             **for**(**unsigned** **int** layerNr=0; layerNr<[slicer](http://192.168.2.213/lxr/ident/curaengine?_i=slicer)->[layers](http://192.168.2.213/lxr/ident/curaengine?_i=layers).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)(); layerNr++)
0193             {
0194                 *//Reporting the outline here slows down the engine quite a bit, so only do so when debugging.*
0195                 *//sendPolygonsToGui("outline", layerNr, slicer->layers[layerNr].z, slicer->layers[layerNr].polygonList);*
0196                [ sendPolygonsToGui](http://192.168.2.213/lxr/ident/curaengine?_i=sendPolygonsToGui)("openoutline", layerNr,[ slicer](http://192.168.2.213/lxr/ident/curaengine?_i=slicer)->[layers](http://192.168.2.213/lxr/ident/curaengine?_i=layers)[layerNr].[z](http://192.168.2.213/lxr/ident/curaengine?_i=z),[ slicer](http://192.168.2.213/lxr/ident/curaengine?_i=slicer)->[layers](http://192.168.2.213/lxr/ident/curaengine?_i=layers)[layerNr].[openPolygons](http://192.168.2.213/lxr/ident/curaengine?_i=openPolygons));
0197             }
0198         }
```

### Step 3. Generate support map (? not sure)

### Step 4. Generate layers part

```C++
0209        [ cura](http://localhost:9012/lxr/ident/curaengine?_i=cura)::[log](http://localhost:9012/lxr/ident/curaengine?_i=log)("Generating layer parts...\n");
0210         **for**(**unsigned** **int**[ volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)=0;[ volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx) <[ slicerList](http://localhost:9012/lxr/ident/curaengine?_i=slicerList).[size](http://localhost:9012/lxr/ident/curaengine?_i=size)();[ volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)++)
0211         {
0212            [ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[volumes](http://localhost:9012/lxr/ident/curaengine?_i=volumes).[push_back](http://localhost:9012/lxr/ident/curaengine?_i=push_back)([SliceVolumeStorage](http://localhost:9012/lxr/ident/curaengine?_i=SliceVolumeStorage)());
0213            [ createLayerParts](http://localhost:9012/lxr/ident/curaengine?_i=createLayerParts)([storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[volumes](http://localhost:9012/lxr/ident/curaengine?_i=volumes)[[volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)],[ slicerList](http://localhost:9012/lxr/ident/curaengine?_i=slicerList)[[volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)],[ config](http://localhost:9012/lxr/ident/curaengine?_i=config).[fixHorrible](http://localhost:9012/lxr/ident/curaengine?_i=fixHorrible) & ([FIX_HORRIBLE_UNION_ALL_TYPE_A](http://localhost:9012/lxr/ident/curaengine?_i=FIX_HORRIBLE_UNION_ALL_TYPE_A) |[ FIX_HORRIBLE_UNION_ALL_TYPE_B](http://localhost:9012/lxr/ident/curaengine?_i=FIX_HORRIBLE_UNION_ALL_TYPE_B) |[ FIX_HORRIBLE_UNION_ALL_TYPE_C](http://localhost:9012/lxr/ident/curaengine?_i=FIX_HORRIBLE_UNION_ALL_TYPE_C)));
0214             **delete**[ slicerList](http://localhost:9012/lxr/ident/curaengine?_i=slicerList)[[volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)];
0215
0216             *//Add the raft offset to each layer.*
0217             **for**(**unsigned** **int** layerNr=0; layerNr<[storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[volumes](http://localhost:9012/lxr/ident/curaengine?_i=volumes)[[volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)].[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers).[size](http://localhost:9012/lxr/ident/curaengine?_i=size)(); layerNr++)
0218                [ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[volumes](http://localhost:9012/lxr/ident/curaengine?_i=volumes)[[volumeIdx](http://localhost:9012/lxr/ident/curaengine?_i=volumeIdx)].[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr].[printZ](http://localhost:9012/lxr/ident/curaengine?_i=printZ) +=[ config](http://localhost:9012/lxr/ident/curaengine?_i=config).[raftBaseThickness](http://localhost:9012/lxr/ident/curaengine?_i=raftBaseThickness) +[ config](http://localhost:9012/lxr/ident/curaengine?_i=config).[raftInterfaceThickness](http://localhost:9012/lxr/ident/curaengine?_i=raftInterfaceThickness);
0219         }

[http://localhost:9012/lxr/source/curaengine/src/layerPart.cpp#0052](http://localhost:9012/lxr/source/curaengine/src/layerPart.cpp#0052)
```

createLayerParts

```C++
0052 **void**[ createLayerParts](http://localhost:9012/lxr/ident/curaengine?_i=createLayerParts)([SliceVolumeStorage](http://localhost:9012/lxr/ident/curaengine?_i=SliceVolumeStorage)&[ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage),[ Slicer](http://localhost:9012/lxr/ident/curaengine?_i=Slicer)*[ slicer](http://localhost:9012/lxr/ident/curaengine?_i=slicer), **int** unionAllType)
0053 {
0054     **for**(**unsigned** **int** layerNr = 0; layerNr <[ slicer](http://localhost:9012/lxr/ident/curaengine?_i=slicer)->[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers).[size](http://localhost:9012/lxr/ident/curaengine?_i=size)(); layerNr++)
0055     {
0056        [ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers).[push_back](http://localhost:9012/lxr/ident/curaengine?_i=push_back)([SliceLayer](http://localhost:9012/lxr/ident/curaengine?_i=SliceLayer)());
0057        [ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr].[sliceZ](http://localhost:9012/lxr/ident/curaengine?_i=sliceZ) =[ slicer](http://localhost:9012/lxr/ident/curaengine?_i=slicer)->[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr].[z](http://localhost:9012/lxr/ident/curaengine?_i=z);
0058        [ storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr].[printZ](http://localhost:9012/lxr/ident/curaengine?_i=printZ) =[ slicer](http://localhost:9012/lxr/ident/curaengine?_i=slicer)->[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr].[z](http://localhost:9012/lxr/ident/curaengine?_i=z);
0059        [ createLayerWithParts](http://localhost:9012/lxr/ident/curaengine?_i=createLayerWithParts)([storage](http://localhost:9012/lxr/ident/curaengine?_i=storage).[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr], &[slicer](http://localhost:9012/lxr/ident/curaengine?_i=slicer)->[layers](http://localhost:9012/lxr/ident/curaengine?_i=layers)[layerNr], unionAllType);
0060     }
0061 }
```
=>

```C++
0021 **void**[ createLayerWithParts](http://localhost:9012/lxr/ident/curaengine?_i=createLayerWithParts)([SliceLayer](http://localhost:9012/lxr/ident/curaengine?_i=SliceLayer)& storageLayer,[ SlicerLayer](http://localhost:9012/lxr/ident/curaengine?_i=SlicerLayer)*[ layer](http://localhost:9012/lxr/ident/curaengine?_i=layer), **int** unionAllType)
```

1. Loop through each layer

2. Create parts (island) in each layer by clipping closed polygons

Upon finishing slicing, object is sliced by layers and clipper has parts on each layers.

## Part IV. fffProcessor::processSliceData

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0224](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0224)

### TODO - Overview:

give a summary.

### TODO - Step 1. Generate insects for each part in each layers

### TODO - Step 2. Ooze shield

### TODO - Step 3. Generate skins and sparse

### TODO - Step 4. Generate skirt

### TODO - Step 5. Generate raft

## Part V. fffProcessor::writeGCode

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0338](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0338)

Line 0338-0434: Ignore G code setup.

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0434](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0434)

Starting from line 0434:

### TODO - Overview

give a summary.

### Key data structure

1. **gcode** is an object of the class **GCodeExport**. Part of private member in **fffProcessor**

2. Several **xxxConfig** is an object of the class **GCodePathConfig**. Part of private member in **fffProcessor**

3. In each layer loop in fffProcessor.writeGCode, Create an object **gcodeLayer** of class **GCodePlanner. **Constructor -- [GCodePlanner](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePlanner)::[GCodePlanner](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePlanner)([GCodeExport](http://192.168.2.213/lxr/ident/curaengine?_i=GCodeExport)&[ gcode](http://192.168.2.213/lxr/ident/curaengine?_i=gcode), int travelSpeed, int[ retractionMinimalDistance](http://192.168.2.213/lxr/ident/curaengine?_i=retractionMinimalDistance))

### Algorithm

Loop through each layer:

1. Set extrusionWidth, special treatment for layer 0

2. Setup config per each type -- GCodePathConfig object defined in class fffProcessor

```C++
0025    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ skirtConfig](http://192.168.2.213/lxr/ident/curaengine?_i=skirtConfig);
0026    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ inset0Config](http://192.168.2.213/lxr/ident/curaengine?_i=inset0Config);
0027    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ insetXConfig](http://192.168.2.213/lxr/ident/curaengine?_i=insetXConfig);
0028    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ infillConfig](http://192.168.2.213/lxr/ident/curaengine?_i=infillConfig);
0029    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ skinConfig](http://192.168.2.213/lxr/ident/curaengine?_i=skinConfig);
0030    [ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)[ supportConfig](http://192.168.2.213/lxr/ident/curaengine?_i=supportConfig);
```

1.  setExtrusion based on layer #

2. Create an object **gcodeLayer** of class **GCodePlanner. **One gcodeLayer object per each layer.

3. Set pos of z axis

4. Reset x, y position to INT32_MIN (-2147483648)

5. If print support first, call addSupportToGCode ([http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0711](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0711))

6. Loop through each volume, call **addVolumeToGCode** to generate path. ([http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0526](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0526))

7. If print support after, call **addSupportToGCode**

8. Call **forceMinimalLayerTime** of **GCodePlanner**. (http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0556) Calculate total time spent on this layer = extrude time + travel time. If time less than desired, slow down the print speed.

9. Determine fan speed

10. Call **GCodeExport** **gcode**.**writeFanCommand** to output M code to control fan speed

11. Call **[GCodePlanne**r](#heading=h.pd6cv1xmosnr)[ gcodeLayer](#heading=h.pd6cv1xmosnr)[.writeGCode](#heading=h.pd6cv1xmosnr) to output G code. The paths already generated in **GCodePlanner.paths : vector<GCodePath>**. Loop through each path to generate actual GCode. **TODO: check GCodePlanner::writeGCode!!! **([http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0608](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0608))

End of writeGocde.

### fffProcessor::addVolumeToGcode

Ignore simple setting

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0590](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0590)

First, sort parts order with **PathOrderOptimizer**. The starting point doesn’t make any sense.

Loop through each part by the optimized order of PathOptimizer:

1. Determine comb and always retract setting

2. Set fill angle and extrusionWidth according to the layer

3. Depending on the printing order of perimeter and infill, run the following by order accordingly:

    1. **[addInfillToGCod**e](#heading=h.u2rg05ppbmp0) ([http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0651](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0651))

    2. **[addInsetToGCod**e](#heading=h.f8omwc79ankb)[ ](#heading=h.f8omwc79ankb)([http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0690](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0690)) TODO: read this!!!

4. Logic related to path generatoin of part->skinOutline, use function **generateLineInfill**

5. If enable combing == no skin, set always retraction true and set gcodeLayer->comb as nullptr

6. Sort skinPolygons polygons by gcodeLayer.**addPolygonsByOptimzers**

7. Line 0645: combing prevent retract on the perimeter.  Some logic to force path change. **[GCodePlanner gcodeLayer.moveInsideCombBoundar**y](#heading=h.8jvi37lq02zl).([http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0512](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0512)) TODO: read GCodePlanner::moveInsideCombBoundary!!!

End of looping part

Rest gcodeLayer.setCombBoundary(nullptr)

End of addVolumeToGcode

### fffProcessor::addInfillToGcode

[http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0651](http://192.168.2.213/lxr/source/curaengine/src/fffProcessor.h#0651)

Goal: generate the paths of infill and store them into gcodeLayer reference passed from caller.

```C++
0651     **void**[ addInfillToGCode](http://192.168.2.213/lxr/ident/curaengine?_i=addInfillToGCode)([SliceLayerPart](http://192.168.2.213/lxr/ident/curaengine?_i=SliceLayerPart)*[ part](http://192.168.2.213/lxr/ident/curaengine?_i=part),[ GCodePlanner](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePlanner)&[ gcodeLayer](http://192.168.2.213/lxr/ident/curaengine?_i=gcodeLayer), **int** layerNr, **int**[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth), **int**[ fillAngle](http://192.168.2.213/lxr/ident/curaengine?_i=fillAngle))
```

* 1st argument **part** passed in from the loop. It contains geometry of infill area.

* 2nd argument **gcodeLayer** passed from [layer loop](#heading=h.zaqghzr5vptf) stores generated path.

Inside fffProcessor::addInfillToGcode:

* A **Polygons** object **infillPolygons** are created in the method.

* There are[ 4 different types of infill patterns](#heading=h.15np3cmb1khe) available: automatic(default), grid, line and concentric.

* For each infill pattern method:

    * Input is **parts->sparseOutline**

    * Output is **infillPolygons**

* Then pass generated path **infillPolygons**  into **GCodePlanner** [gcodeLayer](http://192.168.2.213/lxr/ident/curaengine?_i=gcodeLayer).[addPolygonsByOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=addPolygonsByOptimizer) to sort and add **infillPolygons** into GCodePlanner with **infillConfigs**. See below:

#### GCodePlanner::addPolygonsByOptimizer

This method optimizes infill paths in the forms of Polygons and then store them

See comment and code:

[http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0543](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0543)

```C++
0543 **void**[ GCodePlanner](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePlanner)::[addPolygonsByOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=addPolygonsByOptimizer)([Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)&[ polygons](http://192.168.2.213/lxr/ident/curaengine?_i=polygons),[ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)*[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config))
0544 {

// initialize optimizer starting point with lastPosition

// the optimized output result is:

// PathOrderOptimizer::polyOrder -- the order of ploygon

// PathOrderOptimizer.polyStart -- the starting point of polygon
0545    [ PathOrderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=PathOrderOptimizer)[ orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer)([lastPosition](http://192.168.2.213/lxr/ident/curaengine?_i=lastPosition));
0546     **for**(**unsigned** **int**[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)=0;[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)<[polygons](http://192.168.2.213/lxr/ident/curaengine?_i=polygons).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)();[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)++)
0547        [ orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer).[addPolygon](http://192.168.2.213/lxr/ident/curaengine?_i=addPolygon)([polygons](http://192.168.2.213/lxr/ident/curaengine?_i=polygons)[[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)]);
0548    [ orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer).[optimize](http://192.168.2.213/lxr/ident/curaengine?_i=optimize)();
0549     **for**(**unsigned** **int**[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)=0;[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)<[orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer).[polyOrder](http://192.168.2.213/lxr/ident/curaengine?_i=polyOrder).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)();[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)++)
0550     {

// store them
0551         **int**[ nr](http://192.168.2.213/lxr/ident/curaengine?_i=nr) =[ orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer).[polyOrder](http://192.168.2.213/lxr/ident/curaengine?_i=polyOrder)[[i](http://192.168.2.213/lxr/ident/curaengine?_i=i)];
0552        [ addPolygon](http://192.168.2.213/lxr/ident/curaengine?_i=addPolygon)([polygons](http://192.168.2.213/lxr/ident/curaengine?_i=polygons)[[nr](http://192.168.2.213/lxr/ident/curaengine?_i=nr)],[ orderOptimizer](http://192.168.2.213/lxr/ident/curaengine?_i=orderOptimizer).[polyStart](http://192.168.2.213/lxr/ident/curaengine?_i=polyStart)[[nr](http://192.168.2.213/lxr/ident/curaengine?_i=nr)],[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config));
0553     }
0554 }
```

#### GCodePlanner::addPolygon -- FINISH ME!

[http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0529](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0529)

```C++
0529 **void**[ GCodePlanner](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePlanner)::[addPolygon](http://192.168.2.213/lxr/ident/curaengine?_i=addPolygon)([PolygonRef](http://192.168.2.213/lxr/ident/curaengine?_i=PolygonRef)[ polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon), **int** startIdx,[ GCodePathConfig](http://192.168.2.213/lxr/ident/curaengine?_i=GCodePathConfig)*[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config))
0530 {
0531    [ Point](http://192.168.2.213/lxr/ident/curaengine?_i=Point)[ p0](http://192.168.2.213/lxr/ident/curaengine?_i=p0) =[ polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon)[startIdx];
0532    [ addTravel](http://192.168.2.213/lxr/ident/curaengine?_i=addTravel)([p0](http://192.168.2.213/lxr/ident/curaengine?_i=p0));
0533     **for**(**unsigned** **int**[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)=1;[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)<[polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)();[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)++)
0534     {
0535        [ Point](http://192.168.2.213/lxr/ident/curaengine?_i=Point)[ p1](http://192.168.2.213/lxr/ident/curaengine?_i=p1) =[ polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon)[(startIdx +[ i](http://192.168.2.213/lxr/ident/curaengine?_i=i)) %[ polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)()];
0536        [ addExtrusionMove](http://192.168.2.213/lxr/ident/curaengine?_i=addExtrusionMove)([p1](http://192.168.2.213/lxr/ident/curaengine?_i=p1),[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config));
0537        [ p0](http://192.168.2.213/lxr/ident/curaengine?_i=p0) =[ p1](http://192.168.2.213/lxr/ident/curaengine?_i=p1);
0538     }
0539     **if** ([polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon).[size](http://192.168.2.213/lxr/ident/curaengine?_i=size)() > 2)
0540        [ addExtrusionMove](http://192.168.2.213/lxr/ident/curaengine?_i=addExtrusionMove)([polygon](http://192.168.2.213/lxr/ident/curaengine?_i=polygon)[startIdx],[ config](http://192.168.2.213/lxr/ident/curaengine?_i=config));
0541 }
```

### fffProcessor::addInsetToGcode

[http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0053](http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0053)

### Infill functions

#### generateAutomaticInfill (Infill.cpp)

[http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0019](http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0019)

The logic is actually hard coded:

lineSpacing = [config](http://192.168.2.213/lxr/ident/curaengine?_i=config).[sparseInfillLineDistance = ](http://192.168.2.213/lxr/ident/curaengine?_i=sparseInfillLineDistance)5 * extrusionWidth

```C++
0043    [ SETTING](http://192.168.2.213/lxr/ident/curaengine?_i=SETTING)([sparseInfillLineDistance](http://192.168.2.213/lxr/ident/curaengine?_i=sparseInfillLineDistance), 100 *[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth) / 20);
```

The logic always choose grid over line due to default value and formula above.

```C++
0023     **if** (lineSpacing >[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth) * 4)
0024     {
0025        [ generateGridInfill](http://192.168.2.213/lxr/ident/curaengine?_i=generateGridInfill)([in_outline](http://192.168.2.213/lxr/ident/curaengine?_i=in_outline),[ result](http://192.168.2.213/lxr/ident/curaengine?_i=result),[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth), lineSpacing,
0026                           [ infillOverlap](http://192.168.2.213/lxr/ident/curaengine?_i=infillOverlap), rotation);
0027     }
0028     **else**
0029     {
0030        [ generateLineInfill](http://192.168.2.213/lxr/ident/curaengine?_i=generateLineInfill)([in_outline](http://192.168.2.213/lxr/ident/curaengine?_i=in_outline),[ result](http://192.168.2.213/lxr/ident/curaengine?_i=result),[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth), lineSpacing,
0031                           [ infillOverlap](http://192.168.2.213/lxr/ident/curaengine?_i=infillOverlap), rotation);
0032     }
```

#### generateGridInfill (Infill.cpp)

[http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0035](http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0035)

It generate path with two set of lines by **generateLineInfill**, one of which are rotate 90 degree from the original rotation.

#### generateLineInfill (Infill.cpp)

[http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0053](http://192.168.2.213/lxr/source/curaengine/src/infill.cpp#0053) TODO: read details if necessary

**void**[ generateLineInfill](http://192.168.2.213/lxr/ident/curaengine?_i=generateLineInfill)(**const**[ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)&[ in_outline](http://192.168.2.213/lxr/ident/curaengine?_i=in_outline),[ Polygons](http://192.168.2.213/lxr/ident/curaengine?_i=Polygons)&[ result](http://192.168.2.213/lxr/ident/curaengine?_i=result), **int**[ extrusionWidth](http://192.168.2.213/lxr/ident/curaengine?_i=extrusionWidth), **int** lineSpacing, **int**[ infillOverlap](http://192.168.2.213/lxr/ident/curaengine?_i=infillOverlap), **double** rotation)

* In_outline -- input outline

* Result

* extensionWidth

* lineSpacing

* infillOverlp

* Rotation

### [TODO] GCodePlanner::moveInsideCombBoundary

[http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0512](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0512)

### [TODO] GCodePlanner::writeGCode

[http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0608](http://192.168.2.213/lxr/source/curaengine/src/gcodeExport.cpp#0608)

Loop through generated paths (GCodePath) and config to generate GCode.
