---
sidebar_label: 'Sunburst'
title: 'Viz - Sunburst'
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# <img src='/img/sunburst.svg' style={{height:'1.2em', verticalAlign:'middle', marginRight:'0.4em'}} /> Viz - Sunburst

Explore hierarchical data structures using the Sunburst Chart extension, perfect for visualizing nested relationships in Tableau.

### First Steps

Add a dimension to the Layer mark card and a measure to the Value mark card.

![Marks card](/media/sunbusrt_mark_card.png)

### Data Format

The data must be hierarchical and contain only values greater than zero.

### Customization


Click the format extension button in the mark card to customize the Sunburst. Three methods are available:

- **Direct**: Enter a value directly in the window.
- **Parameter**: Select a parameter; its value defines the characteristic.
- **Field**: Select a field in the sheet; its values define the element aspects. To appear in the list, add the field to the **Detail** shelf on the Marks card.

| Name            | Default | Accepted Values | Additional Information |
|-----------------|---------|----------------|-------------------------|
| background color| white   | HTML names, hexadecimal, rgb. [See color names and codes](https://htmlcolorcodes.com/color-names/) | Ex: LightBlue, #ADD8E6, rgb(173, 216, 230). |
| data color      | none    | HTML names, hexadecimal, rgb |
| palette         | none    | tableau 10, tableau 20, colorblind, seattle grays, traffic light, miller stone, superfishel stone, nuriel stone, jewel bright, summer, winter, green-orange-teal, red-blue-brown, purple-pink-gray, hue circle |
| number layers   | 2       | Number |
| layers padding  | 1       | Number | Space between layers |
| layers size     | none    | none, asc, desc |
| percentage      | false   | true, false | Display percentages below the labels |
| display values  | false   | true, false | Display the value of each arc inside the arc, formatted like the measure in the worksheet. Shown with the percentage when both are enabled. |
| rotate labels   | false   | false, all, first |
| font size       | 10      | Numbers |  |

### Step by step tutorial

Watch this tutorial video to learn how to create a Sunburst chart with the Sample - Superstore datasource:

<video src={useBaseUrl('/media/sunburst-viz-add-extension.mp4')} controls width="600">
  Your browser does not support the video tag.
  </video>


After adding the extension, add data to the Layer and Value mark cards.

<video src={useBaseUrl('/media/sunburst-viz-display-graph.mp4')} controls width="600">
  Your browser does not support the video tag.
</video>


You can further customize the Sunburst. In this example, the color of the Sunburst is controlled by a field added to the Detail mark card. A parameter customizes the number of layers. The layer size and label rotation are set by selecting values in the dropdown menu.

<video src={useBaseUrl('/media/sunburst-viz-custom.mp4')} controls width="600">
  Your browser does not support the video tag.
</video>


Highlight part of the Sunburst by clicking a node. Double-click a node to drill down. Double-click the central circle to drill up.

<video src={useBaseUrl('/media/sunburst-viz-actions.mp4')} controls width="600">
  Your browser does not support the video tag.
</video>
