# Documentation


* [Introduction](#Introduction)  
* [Installation](#Installation)      
* [Getting Started](#Installation)  
* [Global Config](#Global_Config)                    
* [Charts](#Charts)       
     * [Clustered Vertical Bar Chart](#CLUSTERED_VERTICAL_BAR_CHART)    
     * [Clustered Horizontal Bar Chart](#CLUSTERED_HORIZONTAL_BAR_CHART)    
     * [Stacked Vertical Bar Chart](#STACKED_VERTICAL_BAR_CHART)     
     * [Stacked Horizontal Bar Chart](#STACKED_HORIZONTAL_BAR_CHART)     
     * [Line Chart](#LINE_CHART)      
     * [Combo Chart](#COMBO_CHART)       
     * [Pie Chart](#PIE_CHART)       
     * [Doughnut Chart](#DOUGHNUT_CHART)       
     * [Gauge Chart](#GAUGE_CHART)       
     * [Scatter Plot Chart](#SCATTER_PLOT_CHART)       
     * [InfoGraphics Chart](#INFOGRAPHICS_CHART)       
     * [KPI Chart](#KPI_CHART)       
     * [Bullet Chart](#BULLET_CHART)      
     * [BoxPlot Chart](#BOXPLOT_CHART)  
     * [Text Object](#TEXT_OBJECT)     
     * [Sankey Chart](#SANKEY_CHART)       
     * [Table](#TABLE)       
     * [PivotTable](#PIVOTTABLE)    
     * [Map](#MAP)    
     * [TreeMap](#TREEMAP)    
     * [HeatMap](#HEATMAP)  
     
# Introduction
Data Visualization can be understood as a graphical presentation of data to uncover the underlying information that it holds and allow the users to identify the patterns present in it. By delivering information in a vibrant and interactive structure it facilitates users to make quick decisions based upon their roles. What makes a data visualization even more powerful is its ability to process data in real time allowing immediacy in making a decision. On contrary to batch or event-driven visualization real-time analytics is the state of the art tool for any individual or organisation who must take tactical or operational decisions on the fly.

With support for more than 20 different basic and advanced visualizations, the users can view the data from various dimensions whether it be for distribution analytics, relationship analytics or comparison analytics. The Flair BI visualization library is completely open source, allowing any data enthusiasts to use it to create their own custom Business Intelligence tool or simply use the visualizations in their personal projects.

# Installation
Flair-Visualizations can be installed via npm or bower. It is recommended to get Flair-Visualizations this way.

## npm 
``` 
npm install flair-visualizations
```

## bower 
```
bower install flair-visualizations
```

# Global_Config
* ### Body Properties (These are common for all visualizations)
      
| Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values      |
|-------------------|-----------------------|---------------------------------------------------|---------------|----------------------|
| Show X Axis       | showXaxis            | Boolean that says if x axis should be shown       | TRUE          | True|False            |
| Show Y Axis       | showYaxis            | Boolean that says if y axis should be shown       | TRUE          | True|False            |
| X Axis Colour     | xAxisColor           | Colour of X axis                                  | #676a6c       |                       |
| Y Axis Colour     | yAxisColor           | Colour of Y axis                                  | #676a6c       |                       |
| Show X Axis Label | showXaxisLabel       | Boolean that says if x axis label should be shown | TRUE          | True|False            |
| Show Y Axis Label | showYaxisLabel       | Boolean that says if y axis label should be shown | TRUE          | True|False            |
| Show Legend       | showLegend           | Boolean that says if legend should be shown       | TRUE          | True|False            |
| Legend position   | legendPosition       | Legend position with sides                        | Top          | Top|bottom|left|right |
| Show Grid         | showGrid             | Boolean to Show Grid or not                       | TRUE          | True|False            |
| Stacked           | stacked              | Boolean that says if chart is stacked             | TRUE          | True|False            |        
# Charts    

## CLUSTERED_VERTICAL_BAR_CHART
In Flair-BI, Clustered Vertical Bar Chart one type visualization that display the data from the same category into a cluster.

Open Flair BI application and create one data-set after that using that data-set create dashboard and view. [see how to create dashboard and view](https://github.com/viz-centric/flair-bi/wiki/Tutorial---Get-Started-with-VizCentric-Flair-BI)

### Create Clustered Vertical Bar Chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Clustered Vertical Bar Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Clustered%20Vertical%20Bar%20Chart%20click.png)

* when you click on Clustered Vertical bar charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Clustered Vertical Bar Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

    
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Clustered Vertical Bar Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Clustered Vertical Bar Chart allow to select **one or more measure**,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/verticalbarchart.gif)

 ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          | Normal/Italique/Oblique                 |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |   Normal/Bold/100-900                    |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        

### Clustered Vertical Bar Chart

       <kbd>![Clustered Horizontal Bar Chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Clustered%20Horizontal%20Bar%20Chart.png)</kbd>        

## CLUSTERED_HORIZONTAL_BAR_CHART

In Flair-BI, Clustered horizontal Bar Chart one type visualization that display the data from the same category into a cluster.

Open Flair BI application and create one data-set after that using that data-set create dashboard and view. [see how to create dashboard and view](https://github.com/viz-centric/flair-bi/wiki/Tutorial---Get-Started-with-VizCentric-Flair-BI)

### Create Clustered horizontal Bar Chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Clustered horizontal Bar Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Clustered%20Horizontal%20Bar%20Chart_click.png)

* when you click on Clustered horizontal bar charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Clustered horizontal Bar Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Clustered horizontal Bar Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Clustered horizontal Bar Chart allow to select **one or more measure**,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![]( https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/horizonalbarchart.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          |    Normal/Italique/Oblique                   |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |       Normal/Bold/100-900                |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        

### Clustered horizontal Bar Chart

        <kbd>![Clustered Horizontal Bar Chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Clustered%20Horizontal%20Bar%20Chart.png)</kbd>

## STACKED_HORIZONTAL_BAR_CHART

In Flair-BI, Stacked horizontal Bar Chart one type visualization that display the data from the same category into a cluster.

Open Flair BI application and create one data-set after that using that data-set create dashboard and view. [see how to create dashboard and view](https://github.com/viz-centric/flair-bi/wiki/Tutorial---Get-Started-with-VizCentric-Flair-BI)

### Create Stacked horizontal Bar Chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Stacked horizontal Bar Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Stacked%20Horizontal%20Bar%20Chart_click.png)

* when you click on Stacked horizontal bar charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Stacked horizontal Bar Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Stacked horizontal Bar Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Stacked horizontal Bar Chart allow to select **one or more measure**,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![]( https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/shorizontal.gif)
  
* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          |     Normal/Italique/Oblique                 |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          | Normal/Bold/100-900                     |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |

### Demo for Stacked horizontal Bar Chart

        <kbd>![/Stacked Horizontal Bar Chart.](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Stacked%20Horizontal%20Bar%20Chart.png)</kbd>
        

## STACKED_VERTICAL_BAR_CHART


In Flair-BI, Stacked Vertical Bar Chart one type visualization that display the data from the same category into a cluster.

Open Flair BI application and create one data-set after that using that data-set create dashboard and view. [see how to create dashboard and view](https://github.com/viz-centric/flair-bi/wiki/Tutorial---Get-Started-with-VizCentric-Flair-BI)

### Create Stacked Vertical Bar Chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Stacked Vertical Bar Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Stacked%20Vertical%20Bar%20Chart_click.png)

* when you click on Stacked Vertical bar charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Stacked Vertical Bar Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Stacked Vertical Bar Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Stacked Vertical Bar Chart allow to select **one or more measure**,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

   ![]( https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/sverticalbarchart.gif)


* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          | Normal/Italique/Oblique                     |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |   Normal/Bold/100-900                   |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        
### Demo for Stacked Vertical Bar Chart

        <kbd>![Stacked  Vertical Bar Chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Stacked%20Vertical%20Bar%20Chart.png)</kbd>

## LINE_CHART


In Flair-BI, Line Chart is one type visualization that used to compare changes over the same period of time for more than one category.

**When to use Line Chart**

* Line chart are used when you want to compare data for short and long time duration.
* If your data change overt time than line chart is best option to show your data.
* Line chart is also used to compare changes over the same period of time for more than one category.

### Create Line chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Line Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/line_chart_click.png)

* when you click on Line charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Line Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Line Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Line Chart allow **one or more** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/line.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          |  Normal/Italique/Oblique                     |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |   Normal/Bold/100-900                    |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        | Line Chart Point type | pointType             | Type of points                                    | Circle          | Circle,Cross,CrossRot,Dash,Line,Rect,RectRounded,RectRot,Star,Triangle |
        | Line Type             | lineType              | Types of line charts                              | Line          | Area/Line                                                              |


### Demo for Line Chart

        <kbd>![Line Chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/line.png)</kbd>

## COMBO_CHART


In Flair-BI, Combo Chart is one type visualization that use to display different types of data in one chart. combo chart is combination of bar chart,line chart and area chart.

**When to use Combo Chart**

* Combo chart are used when you want to comparing different types of data in one chart.
* Combo chart is best if you want to show how one category is effected by another category.

### Create Combo chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Combo Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/comboclick.png)

* when you click on Combo charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Combo Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Combo Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Combo Chart allow **one or more** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/combo.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 4        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          | Normal/Italique/Oblique  |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |    Normal/Bold/100-900                   |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        | Line Chart Point type | pointType             | Type of points                                    | Circle          | Circle,Cross,CrossRot,Dash,Line,Rect,RectRounded,RectRot,Star,Triangle |
        | Line Type             | lineType              | Types of line charts                              | Line          | Area/Line                                                              |
        | Combo chart type      | comboChartType        | line or bar                                       | Bar          | Bar/Line                                                               |

### Demo for Combo Chart

          <kbd>![Combo chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/combo.png)</kbd>

## PIE_CHART

In Flair-BI, Pie Chart one type visualization that show data comparison.

### When to use Pie chart
* Pie charts are best to use when you are trying to compare parts of a whole. They do not show changes over time.
* If you have a small number of categories to compare then pie chart is best option to show your data.
* Pie charts used to display data in percentage and that percentage indicate each category that provided next to the corresponding slice of pie.

### Create Pie chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Pie Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pieclick.png)

* when you click on Pie charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Pie Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Pie Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Pie Chart allow **only one** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pie.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 0        |

* ### Configuration Properties    
    * ####  Viz Properties
        | Property Name  | Config Property Name | Description                                                    | Default Value | Possible Values        |
        |----------------|----------------------|----------------------------------------------------------------|---------------|------------------------|
        | Show value as  | valueAs              | show labels as option in piece lable                           | Label          | Label/Percentage/Value |
        | Value as Arc   | valueAsArc           | Boolean that says value on the segment should be in arc or not | TRUE           | true/false             |
        | Value position | valuePosition        | Position of value outside or inside pie segment                | Border          | Border/Outside         |
        
### Demo for Pie Chart

           <kbd>![pie chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pie.png)</kbd>   

     
## DOUGHNUT_CHART

In Flair-BI, Doughnut Chart one type visualization that use to show data comparison. doughnut chart is a variant of the pie chart.

### When to use Doughnut chart
* Doughnut charts are best to use when you are trying to compare parts of a whole. They do not show changes over time.
* If you have a small number of categories to compare then pie chart is best option to show your data.
If you want to display additional information like the total of all data values in center of the doughnut chart then you can use Doughnut chart.

### Create Doughnut chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Doughnut Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/DoughnutClick.png)

* when you click on Doughnut charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Doughnut Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Doughnut Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Doughnut Chart allow **only one** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)
   

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/doughnut.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 1        | 0        |

* ### Configuration Properties    
    * ####  Viz Properties
        | Property Name  | Config Property Name | Description                                                    | Default Value | Possible Values        |
        |----------------|----------------------|----------------------------------------------------------------|---------------|------------------------|
        | Show value as  | valueAs              | show labels as option in piece lable                           | Label          | Label/Percentage/Value |
        | Value as Arc   | valueAsArc           | Boolean that says value on the segment should be in arc or not | TRUE           | true/false             |
        | Value position | valuePosition        | Position of value outside or inside pie segment                | Border          | Border/Outside         |
        
     * ####  Dimensions
        | Property Name | Config Property Name | Description                  | Default Value | Possible Values |
        |---------------|----------------------|------------------------------|---------------|-----------------|
        | Display name  | dimensionDisplayName | A Display name for Dimension | Displayname   |                 |
        | Display name  | measureDisplayName   | A Display name for Measure   | Displayname   |                 |
        | Font style    | fontStyle            | Style of fonts               | Normal          |   Normal/Italique/Oblique              |
        | Font weight   | fontWeight           | Weight of fonts              | Normal          |    Normal/Bold/100-900             |
        | Text colour   | fontColor            | The text colour              | #617c8c       |                 |
        | Font size     | fontSize             | Size of fonts                | 9             |                 |
       
### Demo for Doughnut Chart
 
        <kbd>![Doughnut chart](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Doughnut.png)</kbd>


## GAUGE_CHART

In Flair-BI, Gauge charts is one type visualization used to compare source and target data.

### When to use Gauge chart
* If you want compare one measure with anther measure.
* Highlight the gain for a goal.

### Create Gauge chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Gauge Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/gaugeClick.png)

* when you click on Gauge charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Gauge Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Gauge Chart allow **two** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Guage.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 0        | 0        |
| Measures   | 2        | 0        |

* ### Configuration Properties    
    * ####  Viz Properties
        | Property Name | Config Property Name | Description    | Default Value | Possible Values    |
        |---------------|----------------------|----------------|---------------|--------------------|
        | Gauge Type    | gaugeType            | Type of gauges | Half Circle          | Half Circle/Radial |       
        
    * ####  Dimensions 
        | Property Name         | Config Property Name | Description                                | Default Value | Possible Values |
        |-----------------------|----------------------|--------------------------------------------|---------------|-----------------|
        | Value on Points       | targetShowValues     | Show value on points for Target Measure    | FALSE         | True|False      |
        | Display name          | targetDisplayName    | A Display name for Target Measure          | Displayname   |                 |
        | Font style            | targetFontStyle      | Style of fonts for Target Measure          | Normal          | Normal/Italique/Oblique                 |
        | Font weight           | targetFontWeight     | Weight of fonts for Target Measure         | Normal          | Normal/Bold/100-900                |
        | Number format         | targetNumberFormat   | Possible number formats for Target Measure | Actual          | K,M,B,Actual    |
        | Text colour           | targetTextColor      | The text colour for Target Measure         | #617c8c       |                 |
        | Display colour        | targetDisplayColor   | An display colour for Target Measure       | null          |                 |
        | Value on Points       | showValues           | Show value on points                       | FALSE         | True|False      |
        | Display name          | displayName          | A Display name for Measure                 | Displayname   |                 |
        | Font style            | fontStyle            | Style of fonts                             | Normal          | Normal/Italique/Oblique  |
        | Font weight           | fontWeight           | Weight of fonts                            | Normal          |  Normal/Bold/100-900               |
        | Number format         | numberFormat         | Possible number formats                    | Actual          | K,M,B,Actual    |
        | Text colour           | textColor            | The text colour                            | #617c8c       |                 |
        | Display colour        | displayColor         | An display colour                          | null          |                 |
        | Enable Gradient Color | isGradient           | Enable Gradient Color for Source Measure   | FALSE         | True|False      |

### Demo for Gauge Chart

         <kbd>![gauge](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/gauge.png)</kbd>

## TABLE


In Flair-BI, Table Chart is one type visualization that used display data in table format.

**When to use Table Chart**

* Display large amount of data.
* Compare multiple dimension with one or more measure values.

### Create Table chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Table Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/table_click.png)

* when you click on Table charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Table Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Table Chart allow **one or more** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Table Chart allow **one or more** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/table.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 9        |
| Measures   | 1        | 9        |

* ### Configuration Properties    
    * ####  Dimensions
		| Property Name          | Config Property Name            | Description                               | Default Value          | Possible Values         |
	    |------------------------|---------------------------------|-------------------------------------------|------------------------|-------------------------|
		| Display name           | displayNameForDimension         | A Display name for Dimension              | Displayname            |                         |
		| Font style             | fontStyleForDimension           | Style of fonts for Dimension              | Normal                 | Normal/Italique/Oblique |
		| Font weight            | fontWeightForDimension          | Weight of fonts for Dimension             | Normal                 | Normal/Bold/100-900     |
		| Text colour            | textColorForDimension           | The text colour for Dimension             | #617c8c                |                         |
		| Font size              | fontSizeForDimension            | Size of fonts for Dimension               | 9                      |                         |
		| Cell colour            | cellColorForDimension           | Cell colour for table cells for Dimension | rgba(255, 255, 255, 1) |                         |
		| Text colour expression | textColorExpressionForDimension | The text colour expression for Dimension  | null                   |                         |
		| Text alignment         | textAlignmentForDimension       | Alignment of text for Dimension           | Center                 | Center/Left/Right       |
	
	* ####  Measures	
		| Property Name          | Config Property Name          | Description                                        | Default Value          | Possible Values         |
		|------------------------|-------------------------------|----------------------------------------------------|------------------------|-------------------------|
		| Display name           | displayNameForMeasure         | A Display name for Measure                         | Displayname            |                         |
		| Font style             | fontStyleForMeasure           | Style of fonts for Measure                         | Normal                 | Normal/Italique/Oblique |
		| Font weight            | fontWeightForMeasure          | Weight of fonts for Measure                        | Normal                 | Normal/Bold/100-900     |
		| Text colour            | textColorForMeasure           | The text colour for Measure                        | #617c8c                |                         |
		| Font size              | fontSizeForMeasure            | Size of fonts for Measure                          | 9                      |                         |
		| Cell colour            | cellColorForMeasure           | Cell colour for table cells for Measure            | rgba(255, 255, 255, 1) |                         |
		| Text colour expression | textColorExpressionForMeasure | The text colour expression for Measure             | null                   |                         |
		| Cell colour expression | cellColorExpressionForMeasure | Expression to customize cell colour of table cells | null                   |                         |
		| Icon name              | iconNameForMeasure            | An icon name for Measure                           | null                   |                         |
		| Icon Expression        | iconExpressionForMeasure      | An icon expression for Measure                     | null                   |                         |
		| Text alignment         | textAlignmentForMeasure       | Alignment of text for Measure                      | Center                 | Center/Left/Right       |
		| Icon position          | iconPositionForMeasure        | An icon position for Measure                       | Center                 | Center/Left/Right       |
		| Number format          | numberFormatForMeasure        | Possible number formats for Measure                | Actual                 | K,M,B,Actual            |

### Demo for Table Chart

       <kbd>![table](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/table.png)</kbd>		
		
## PIVOTTABLE


In Flair-BI,Pivot Table Chart is one type visualization that used display data in table format and get summarized information.

**When to use Table Chart**

* Display large amount of data.
* If you want summarizes statistics date for dataset then pivot table in best choice.

### Create Pivot Table chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Pivot Table Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pivot%20tableclick.png)

* when you click on Pivot Table its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Pivot Table container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Pivot Table Chart allow **one or more** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Pivot Table Chart allow **one or more** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pivottable.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 4        |
| Measures   | 1        | 9        |

* ### Configuration Properties    
    * ####  Dimensions		
		| Property Name          | Config Property Name            | Description                               | Default Value          | Possible Values         |
		|------------------------|---------------------------------|-------------------------------------------|------------------------|-------------------------|
		| Display name           | displayNameForDimension         | A Display name for Dimension              | Displayname            |                         |
		| Font style             | fontStyleForDimension           | Style of fonts for Dimension              | Normal                 | Normal/Italique/Oblique |
		| Font weight            | fontWeightForDimension          | Weight of fonts for Dimension             | Normal                 | Normal/Bold/100-900     |
		| Text colour            | textColorForDimension           | The text colour for Dimension             | #617c8c                |                         |
		| Font size              | fontSizeForDimension            | Size of fonts for Dimension               | 9                      |                         |
		| Cell colour            | cellColorForDimension           | Cell colour for table cells for Dimension | rgba(255, 255, 255, 1) |                         |
		| Text colour expression | textColorExpressionForDimension | The text colour expression for Dimension  | null                   |                         |
		| Text alignment         | textAlignmentForDimension       | Alignment of text for Dimension           | Center                 | Center/Left/Right       |
		| Pivot                  | isPivoted                       | Pivot the dimension                       | FALSE                  | true/false              |    
		
    * ####  Measures
		| Property Name          | Config Property Name          | Description                                        | Default Value          | Possible Values         |
		|------------------------|-------------------------------|----------------------------------------------------|------------------------|-------------------------|
		| Display name           | displayNameForMeasure         | A Display name for Measure                         | Displayname            |                         |
		| Font style             | fontStyleForMeasure           | Style of fonts for Measure                         | Normal                 | Normal/Italique/Oblique |
		| Font weight            | fontWeightForMeasure          | Weight of fonts for Measure                        | Normal                 | Normal/Bold/100-900     |
		| Text colour            | textColorForMeasure           | The text colour for Measure                        | #617c8c                |                         |
		| Font size              | fontSizeForMeasure            | Size of fonts for Measure                          | 9                      |                         |
		| Cell colour            | cellColorForMeasure           | Cell colour for table cells for Measure            | rgba(255, 255, 255, 1) |                         |
		| Text colour expression | textColorExpressionForMeasure | The text colour expression for Measure             | null                   |                         |
		| Cell colour expression | cellColorExpressionForMeasure | Expression to customize cell colour of table cells | null                   |                         |
		| Icon name              | iconNameForMeasure            | An icon name for Measure                           | null                   |                         |
		| Icon Expression        | iconExpressionForMeasure      | An icon expression for Measure                     | null                   |                         |
		| Text alignment         | textAlignmentForMeasure       | Alignment of text for Measure                      | Center                 | Center/Left/Right       |
		| Icon position          | iconPositionForMeasure        | An icon position for Measure                       | Center                 | Center/Left/Right       |
		| Number format          | numberFormatForMeasure        | Possible number formats for Measure                | Actual                 | K,M,B,Actual            |
		| Icon Font weight       | iconFontWeight                | Weight of icon fonts                               | Normal                 | Normal/Bold/100-900     |
		| Icon colour            | iconColor                     | An Icon colour                                     | null                   |                         |

### Demo for Pivot Table Chart

      <kbd>![pivot table](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/pivot%20table.png)</kbd>
		
## MAP

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 1        |
| Measures   | 1        | 1        |

* ### Configuration Properties    
    * ####  Dimensions		
		| Config Property Name | Description             | Default Value | Possible Values |
		|----------------------|-------------------------|---------------|-----------------|
		| numberFormat         | Possible number formats | Actual        | K,M,B,Actual    |
		| displayColor         | An display colour       | null          |                 |
    * ####  Measures
		| Property Name | Config Property Name | Description      | Default Value | Possible Values |
		|---------------|----------------------|------------------|---------------|-----------------|
		| Border colour | borderColor          | An border colour | null          |                 |
		
## TREEMAP

In Flair-BI, Treemap Chart one type visualization that representing hierarchical data in a tree-like structure.

### When to use Treemap chart
* If you have a display large amount of hierarchical data then treemap is best option to show your data.


### Create Treemap in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Tree map**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/treemapclick.png)

* when you click on Tree map its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Tree map container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Tree map allow **one or two** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Tree map allow **only one** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/treemap.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 1        |
| Measures   | 1        | 0        |

* ### Configuration Properties    
    * ####  Dimensions		
		| Property Name    | Config Property Name   | Description                   | Default Value | Possible Values         |
		|------------------|------------------------|-------------------------------|---------------|-------------------------|
		| Show Labels      | showLabelForDimension  | Boolean to show labels        | TRUE          | true/false              |
		| Colour of labels | labelColorForDimension | Label colours                 | null          | null                    |
		| Display colour   | displayColor           | An display colour             | null          | null                    |
		| Font style       | fontStyleForDimension  | Style of fonts for Dimension  | Normal        | Normal/Italique/Oblique |
		| Font weight      | fontWeightForDimension | Weight of fonts for Dimension | Normal        | Normal/Bold/100-900     |
		| Font size        | fontSizeForDimension   | Size of fonts for Dimension   | 9             |                         |
	
    * ####  Measures		
		| Property Name   | Config Property Name | Description                     | Default Value | Possible Values         |
		|-----------------|----------------------|---------------------------------|---------------|-------------------------|
		| Value on Points | showValues           | Show value on points            | FALSE         | true/false              |
		| Font size       | fontSizeForMes       | Size of fonts                   | 9             |                         |
		| Font style      | fontStyleForMes      | Style of fonts                  | Normal        | Normal/Italique/Oblique |
		| Font weight     | fontWeightForMes     | Weight of fonts                 | Normal        | Normal/Bold/100-900     |
		| Number format   | numberFormat         | Possible number formats         | Actual        | K,M,B,Actual            |
		| Text colour     | valueTextColour      | The text colour                 | #617c8c       |                         |
		| Color Pattern   | colorPattern         | Color pattern to vizualizations | null          | Single/Gradient/Unique  |

### Demo for Treemap Chart

     <kbd>![treemap](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/treemap.png)</kbd>


## HEATMAP


In Flair-BI, Heatmap Chart one type visualization that use to dsiplay graphical representations of data that utilize color-coded systems


### When to use Heatmap chart
* If you want to hightlight the data base on the volume of data then heatmap  chart is used.

### Create Heatmap in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Heatmap**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/heatmapclick.png)

* when you click on Tree map its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Heatmap container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Heatmap allow **one or two** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Heatmap allow **one or more** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/heatmap.gif)


* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 1        |
| Measures   | 1        | 0        |

* ### Configuration Properties    
    * ####  Dimensions		
		| Property Name    | Config Property Name   | Description                   | Default Value | Possible Values         |
		|------------------|------------------------|-------------------------------|---------------|-------------------------|
		| Colour of labels | dimLabelColor          | Label colours                 | null          | null                    |
		| Display name     | displayName            | A Display name                | Displayname   |                         |
		| Font style       | fontStyleForDimension  | Style of fonts for Dimension  | Normal        | Normal/Italique/Oblique |
		| Font weight      | fontWeightForDimension | Weight of fonts for Dimension | Normal        | Normal/Bold/100-900     |
		| Font size        | fontSizeForDimension   | Size of fonts for Dimension   | 9             |                         |
    * ####  Measures
		| Property Name    | Config Property Name   | Description                   | Default Value | Possible Values         |
		|------------------|------------------------|-------------------------------|---------------|-------------------------|
		| Value on Points  | showValues             | Show value on points          | FALSE         | True/False              |
		| Number format    | numberFormat           | Possible number formats       | Actual        | K,M,B,Actual            |
		| Show Icon        | showIcon               | Boolean to show icons         | TRUE          | true/false              |
		| Color Coding     | colourCoding           | Conditional coloring          | null          |                         |
		| Display name     | displayNameForMeasure  | A Display name for Dimension  | Displayname   |                         |
		| Font style       | fontStyleForMeasure    | Style of fonts for Dimension  | Normal        | Normal/Italique/Oblique |
		| Font weight      | fontWeightForMeasure   | Weight of fonts for Dimension | Normal        | Normal/Bold/100-900     |
		| Text colour      | valueTextColour        | The text colour for Dimension | #617c8c       |                         |
		| Font size        | fontSizeForMeasure     | Size of fonts for Dimension   | 9             |                         |
		| Alignment        | valuePosition          | an alignment                  | Left          | Center/Left/Right       |
		| Icon name        | iconNameForMeasure     | An icon name for Measure      | null          |                         |
		| Icon position    | iconPositionForMeasure | An icon position for Measure  | Center        | Center/Left/Right       |
		| Icon Font weight | iconFontWeight         | Weight of icon fonts          | Normal        | Normal/Bold/100-900     |
		| Icon colour      | iconColor              | An Icon colour                | null          |                         |

### Demo of heatmap
		
       <kbd>![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/heatmap.png)</kbd>

			
## BOXPLOT_CHART

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 5        | 0        |

* ### Configuration Properties    
    * ####  Dimensions		
		| Property Name    | Config Property Name | Description             | Default Value | Possible Values |
		|------------------|----------------------|-------------------------|---------------|-----------------|
		| Number format    | numberFormat         | Possible number formats | Actual        | K,M,B,Actual    |
		| Show Labels      | showLabel            | Boolean to show labels  | TRUE          | true/false      |
		| Colour of labels | labelColor           | Label colours           | null          | null            |
    * ####  Measures
		| Property Name    | Config Property Name | Description             | Default Value | Possible Values |
		|------------------|----------------------|-------------------------|---------------|-----------------|
		| Display colour   | displayColor         | An display colour | null        |     |

## BOXPLOT_CHART

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 2        | 0        |

* ### Configuration Properties    
    * ####  Chart Properties		
		| Property Name        | Config Property Name | Description                 | Default Value | Possible Values     |
		|----------------------|----------------------|-----------------------------|---------------|---------------------|
		| Orientation          | orientation          | Orientation of Bullet Chart | Horizontal    | Horizontal/Vertical |
		| Segments             | segments             | No of Segments              | 1             | 1 to 5              |
		| Segment Color Coding | segmentInfo          | Segment Color Coding        | null          |                     |
    * ####  Dimensions		
		| Property Name   | Config Property Name | Description          | Default Value | Possible Values         |
		|-----------------|----------------------|----------------------|---------------|-------------------------|
		| Value on Points | showValues           | Show value on points | FALSE         | true/false              |
		| Font size       | fontSizeForMes       | Size of fonts        | 9             |                         |
		| Font style      | fontStyleForMes      | Style of fonts       | Normal        | Normal/Italique/Oblique |
		| Font weight     | fontWeightForMes     | Weight of fonts      | Normal        | Normal/Bold/100-900     |
    * ####  Measures
		| Property Name  | Config Property Name | Description             | Default Value | Possible Values |
		|----------------|----------------------|-------------------------|---------------|-----------------|
		| Target colour  | targetColor          | Target colour           | #676a6c       | null            |
		| Display colour | displayColor         | An display colour       | null          |                 |
		| Number format  | measureNumberFormat  | Possible number formats | Actual        | K,M,B,Actual    |
		| Number format  | targetNumberFormat   | Possible number formats | Actual        | K,M,B,Actual    |
									
	
## TEXT_OBJECT

In Flair-BI, Text object is one type visualization that use to display text information with formatting.

### Create Text object in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Text object**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Scatter%20plotclick.png)

* when you click on text object its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Text object container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Text object allow **one or more** measures so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

### Demo of Text object

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/textobject.gif)

## SCATTER_PLOT_CHART

In Flair-BI, Scatter plot Chart one type visualization that display relationship between two measure.

Open Flair BI application and create one data-set after that using that data-set create dashboard and view. [see how to create dashboard and view](https://github.com/viz-centric/flair-bi/wiki/Tutorial---Get-Started-with-VizCentric-Flair-BI)

### When to use Scatter plot chart
* Display relationships between two measure.
* Display large number of data-set without regard to time

### Create Scatter plot Chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Scatter plot Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Scatter%20plotclick.png)

* when you click on Scatter plot charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Scatter plot Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Scatter plot Chart allow **two** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Scatter plot Chart allow to select **three**,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/scatter.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 1        | 0        |
| Measures   | 2        | 1        |

* ### Configuration Properties    

    * ####  Dimensions      

        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Display name      | displayName           | A Display name                                    | Displayname   |                       |
        

    * ####  Measures   
        | Property Name     | Config Property Name  | Description                                       | Default Value | Possible Values       |
        |-------------------|-----------------------|---------------------------------------------------|---------------|-----------------------|
        | Value on Points   | showValues            | Show value on points                              | false         | true/false             |
        | Display name      | displayNameForMeasure | A Display name for Measure                        | Displayname   |                       |
        | Font style        | fontStyle             | Style of fonts                                    | Normal          | Normal/Italique/Oblique                 |
        | Font weight       | fontWeight            | Weight of fonts                                   | Normal          |   Normal/Bold/100-900                    |
        | Number format     | numberFormat          | Possible number formats                           | Actual          | K,M,B,Actual           |
        | Text colour       | textColor             | The text colour                                   | #617c8c       |                       |
        | Display colour    | displayColor          | An display colour                                 | null          |                       |
        | Border colour     | borderColor           | An border colour                                  | null          |                       |
        | Font size         | fontSize              | Size of fonts                                     | 9             |                       |
        
### Demo for Scatter plot Chart

     <kbd>![Scatter plot](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/Scatter%20plot.png)</kbd>


## INFOGRAPHICS_CHART 


In Flair-BI, Infographic charts is one type visualization used highlight the KPI information.

### When to use Infographic chart
* When you want to monitory the performance of process.
* Measure the gap between source and target.

### Create Infographic chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Infographic Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/info-graphclick.png)

* when you Click on Infographic charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Gauge Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Infographic Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Infographic Chart allow **only one** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/info.gif)

### Demo for Infographic

    <kbd>![info-graph](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/info-graph.png)</kbd>

## KPI_CHART        

In Flair-BI, KPI charts is one type visualization used highlight the KPI information.

### When to use KPI chart
* When you want to monitory the performance of process.
* Measure the gap between source and target.

### Create KPI chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **KPI Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/KPIclick.png)

* when you Click on KPI charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* KPI Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)

  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* KPI Chart allow **one or two** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/kpi.gif)

### Demo for KPI

     <kbd>![KPI](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/KPI.png)</kbd>

## BULLET_CHART

In Flair-BI, Bullet Chart is one type visualization that used to compare you source value with target value for multiple entity in single category.

**When to use Bullet Chart**

* When you want to monitory the progress towards the target. 
* If you want to check performance of data then also bullet chart is use.

### Create Bullet chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Bullet Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/bulletclick.png)

* when you click on Bullet charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Bullet Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)
  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Bullet Chart allow **only one** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Bullet Chart allow **two** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/bullet.gif)

### Demo for Bullet chart

    <kbd>![bullet](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/bullet.png)</kbd>

## SANKEY_CHART

In Flair-BI, Sankey Chart is one type visualization that used to display flows and their quantities. Arrows of various thickness are used to visualise the quantity in each flow as well as the direction or path in which they flow.

**When to use Sankey Chart**

* Show relations between two dimension. how one category is related with anther category.   

### Create Sankey chart in Flair -BI

* Click on the toggle to enable **EDIT** mode.
  ![enable edit](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/enable_edit.png)

* You can see all the available visualizations by clicking on the **visualization** icon.

  ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_click.png)

* Click on **Sankey Chart**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/sankeyclick.png)

* when you click on Sankey charts its open one **empty container**.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/chart_empty_container.png)

* Sankey Chart container has some options like **tools, live, refresh** etc... click on **tools option**. 

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/tool_click.png)
  
Two ways to create Visualizations :
*  using setting option
*  using drag-drop option

### Steps for setting option
* Click on **settings** option.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/setting_click.png)

* when you click on settings option its open settings right side setting penal that allow to select **dimension and measure** for charts and set property of charts.
    
* Click on **viz-properties** tab to set visualization properties.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/viz_property_click.png)

* Click on **data-properties** tab to select visualization dimension and measure for charts.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/data_property_click.png)

* Sankey Chart allow **two** dimension so select dimension from drop-down. 

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click.png)

* Sankey Chart allow **one** measure,select measures from drop-down and property for that.

   ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click.png)

* Click on save button so you can see visualization in render.

### Steps for drag-drop option

* Click on **Flip** option. when you click on Flip option visualization container flip and allow to drag-drop measures and dimension

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/flip_click.png)

* Click on **dimension** tab to drag-drop dimension for charts.
 
    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_dimension_click1.png)

* Click on **measures** tab to drag-drop measures for charts.

     ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/add_measure_click1.png)

* Click on **Build** option to build visualization. when you click on build visualization is render.

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/build_click.png)

    ![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/sankey.gif)

* ### Attributes       

| Type       | Required | Optional |
|------------|----------|----------|
| Dimensions | 2        | 3        |
| Measures   | 1        | 0        |

* ### Configuration Properties    
    * ####  Dimensions
		| Property Name   | Config Property Name | Description                        | Default Value | Possible Values         |
		|-----------------|----------------------|------------------------------------|---------------|-------------------------|
		| Font style      | fontStyle            | Style of fonts for Dimension       | Normal        | Normal/Italique/Oblique |
		| Font weight     | fontWeight           | Weight of fonts for Dimension      | Normal        | Normal/Bold/100-900     |
		| Font size       | fontSize             | Size of fonts for Dimension        | 9             |                         |
		| Text colour     | textColor            | The text colour for Target Measure | #617c8c       |                         |
		| Value on Points | showValues           | Show value on points               | FALSE         | True/False              |
	* ####  Measures
		| Property Name  | Config Property Name | Description                     | Default Value | Possible Values        |
		|----------------|----------------------|---------------------------------|---------------|------------------------|
		| Number format  | numberFormat         | Possible number formats         | Actual        | K,M,B,Actual           |
		| Color Pattern  | colorPattern         | Color pattern to vizualizations | null          | Single/Gradient/Unique |
		| Display colour | displayColor         | An display colour               | null          |                        |
		| Border colour  | borderColor          | An border colour                | null          |                        |
	
### Demo for sankey chart

     <kbd>![](https://github.com/viz-centric/flair-bi/blob/Visualization_doc/docs/images/Visualization_images/sankey.png)</kbd>