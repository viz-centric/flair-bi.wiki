## How to Schedule a Threshold Alert Report

New in Flair BI 2.3, users can create threshold alerts & scheduled reports from dashboards. This topic describes how you can create threshold alerts & scheduled reports. 

You can create alerts and scheduled reports on each visualization widget on the dashboard if you have the appropriate user permissions to view the dashboard, Flair BI threshold alerts are triggered by conditions you define on the indicator widget that represents a KPI. When a specified threshold condition is met the widget will trigger the alert and send an email, Microsoft teams notifications. In addition, You can share the alerts & reports with other users in your organization 

#### Threshold Alerting works on visualizations that have both dimensions and measures fields; For visualizations with only measures like KPI, threshold alerting can't be used; User sees a GRPC data return exception.

#### If visualization configuration is changed after the report is scheduled visualization will not be sent; It returns "Image cannot be generated error". To overcome this issue user should go to "Reports Workbench" under "Actions" Edit the Report and click "Schedule". This will take a new configuration.

* Click on the toggle to enable **EDIT** mode. 

     ![enable edit](./images/Visualization_images/enable_edit.png)

* Click on **tools** option

     ![](./images/Visualization_images/tool_click.png)

* Select visualization you want to Schedule Threshold Alert Report. Click on the visualization widget menu and hover over the bell icon for Threshold alert & scheduler icon for the scheduled report.

     ![](./images/scheduler_report/4ScheduledReport.PNG)

* Clicking on the scheduler or bell icon opens a popup which lets you select the email & channel. Both email & Channel have to pre-configured. Email & Channel configuration can be done through the "Report Configuration" page in the Admin section.

     ![](./images/scheduler_report/7HomeScreen-ReportConfiguration.PNG)

* In the example screenshot below we have 3 configuration options. Email, Microsoft Teams & Jira. If your organisation uses Slack or Skype that can be configured as well. 

     * Email Configuration

     ![](./images/scheduler_report/1Email_Config.PNG)

     * Microsoft Teams configuration

     ![](./images/scheduler_report/2Teams_Configuration.PNG)

     * Jira configuration 

     ![](./images/scheduler_report/3Jira_Configuration.PNG)


* Once the email & channel configuration is done when clicked on **Scheduler Threshold Alert Report** icon in visualization widget it opens the Schedule Threshold Alert Report

     ![](./images/scheduler_report/5.1ThresholdSchedule.PNG)

* Schedule report UI is slightly different as it doesn't have option to select the measure and set a threshold value whereas Schedule Threshold Alert Report popup has the configuration for reports like Channels, Comments, Measure, Compare, Threshold, Frequency, Start Date and End date.

     ![](./images/scheduler_report/5SchedulerUI.PNG)

* Once report has been scheduled you can see all the scheduled alerts & reports on home page Flair Insights widget. 

     ![](./images/scheduler_report/6Flair_Insights.PNG)

* When clicked on QuickStart > Reports Workbench the user will be navigated to Report Management page to see the detailed logs (as highlighted in the snippet below) for each execution also give the user to manually trigger the report by click on the Play Icon in the Actions menu

     ![](./images/scheduler_report/8ReportManagement.PNG)

* In the Report Logs page user can see the time when the report has been triggered recipient details also provide an option to create Jira for further investigation by clicking on the Jira icon

     ![](./images/scheduler_report/9SchedulerLogs.PNG)

* Once the report is triggered the below example shows the email content with the visualization and data behind that visualization.

     ![](./images/scheduler_report/10Email.PNG)

* Below example shows the Microsoft teams content with the visualization and data behind that visualization.

     ![](./images/scheduler_report/11TeamsNotification.PNG)

* If any anomaly detected which requires further following up user can directly create a Jira from the Report Logs page

     ![](./images/scheduler_report/12JiraTicket.PNG)

* User can get an overview of all the Jira's created from Flair BI Insights through "Task Logger" page under "Report Configuration" section

     ![](./images/scheduler_report/13Jiralog.PNG)

* If a user wishes to schedule a daily reminder email with a list of Jira's that are still open then this can be scheduled by clicking on the "Report Schedule" button in Task Logger page

     ![](./images/scheduler_report/15Jiraschedulealertnotification.PNG)

* User manually trigger this report to be sent by email & MS teams channel; below snippet gives an overview of all open Jira's that have been created from Flair BI Insights


     ![](./images/scheduler_report/14Jiraalertnotification.PNG)



* Below topic explains the Flair Scheduler            
       
     * **Channels** - where you want to receive a report like **email, slack or Stride**
       ![](./images/scheduler_report/selectchannel.png)

     * **Comments** - Comments is display in description of report.
       ![](./images/scheduler_report/entercomment.png)

     * **Frequency** - Frequency is the time interval in which duration you receive a report like every minute, hours, daily, monthly, weekly or yearly. 
       ![](./images/scheduler_report/selectFrequency.png)

     * **Measure** - Select measure from dropdown. 
       ![](./images/scheduler_report/measure.png)

     * **Compare** - Select compare from drop down. 
       ![](./images/scheduler_report/selectFrequency.png)

     * **Threshold** - Enter the threshold value. 
       ![](./images/scheduler_report/threhold_alert.png)

     * **Start Date** - Start date form which date and time you start receiving reports.
     * **End date** - End date still which date and time you stop receiving reports.
        ![](./images/scheduler_report/selectdates.png)

* Click on the Schedule button to schedule a report.

    ![](./images/scheduler_report/schedulerclick.png)

### Demo of Schedule report using Selecting **visualization**
![](./images/scheduler_report/alertreport.gif)