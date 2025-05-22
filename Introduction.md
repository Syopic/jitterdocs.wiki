# Introduction

## About Tiled

**Tiled is a 2D level editor that helps you develop the content of your game. Its primary feature is to edit tile maps of various forms, but it also supports free image placement as well as powerful ways to annotate your level with extra information used by the game. Tiled focuses on general flexibility while trying to stay intuitive.**

In terms of tile maps, it supports straight rectangular tile layers, but also projected isometric, staggered isometric and staggered hexagonal layers. A tileset can be either a single image containing many tiles, or it can be a collection of individual images. In order to support certain depth faking techniques, tiles and layers can be offset by a custom distance and their rendering order can be configured.

The primary tool for editing [tile layers](https://doc.mapeditor.org/en/stable/manual/layers/#tile-layer-introduction) is a stamp brush that allows efficient painting and copying of tile areas. It also supports drawing lines and circles. In addition, there are several selection tools and a tool that does [automatic terrain transitions](https://doc.mapeditor.org/en/stable/manual/terrain/). Finally, it can apply changes based on [pattern-matching](https://doc.mapeditor.org/en/stable/manual/automapping/) to automate parts of your work.

Tiled also supports [object layers](https://doc.mapeditor.org/en/stable/manual/layers/#object-layer-introduction), which traditionally were only for annotating your map with information but more recently they can also be used to place images. You can add rectangle, point, ellipse, polygon, polyline and tile objects. Object placement is not limited to the tile grid and objects can also be scaled or rotated. Object layers offer a lot of flexibility to add almost any information to your level that your game needs.

Other things worth mentioning are the support for adding custom map or tileset formats through plugins, [extending Tiled](https://doc.mapeditor.org/en/stable/manual/scripting/) with JavaScript, the tile stamp memory, [tile animation support](https://doc.mapeditor.org/en/stable/manual/editing-tilesets/#tile-animation-editor) and the [tile collision editor](https://doc.mapeditor.org/en/stable/manual/editing-tilesets/#tile-collision-editor).

<p align="right">
<kbd>:1234: Since Jitter 0.6.2.8</kbd>
</p>

## Getting Started

### Setting up a New Project

When launching Tiled for the first time, we are greeted with the following window:
![image](https://github.com/user-attachments/assets/7f17d532-2784-4884-bb3c-5a65ba6f0a6b)
_Tiled Window_

To make all our assets readily accessible from the Project view, as well as to be able to quickly switch between multiple projects, it is recommended to first set up a [Tiled project](https://doc.mapeditor.org/en/stable/manual/projects/). This is however an entirely optional step that can be skipped when desired.

Choose _File -> New -> New Project… _ to create a new project file. It is recommended to save this file in the root of your project. The directory in which you store the project will be automatically added, so that its files are visible in the Project view.

When necessary, you can add additional folders to the project or replace the one added by default. For example, you could choose to add several top-level folders like “tilesets”, “maps”, “templates”, etc. Right-click in the Project view and choose Add Folder to Project… to add the relevant folders.

<table><tr><td> <b>Note:</b>
You can press <code>Ctrl+Shift+P</code> to open the action search widget, which can provide a faster way to get to actions than looking for them in the menus!
</td></tr></table>

