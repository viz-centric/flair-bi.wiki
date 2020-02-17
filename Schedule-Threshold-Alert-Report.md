## How to Scheduler Threshold Alert Report

New in Flair BI 2.3, users can create threshold alerts & scheduled reports from dashboards. This topic describes how you can create threshold alerts & scheduled reports. 

You can create alerts and scheduled reports on each visualization widget on the dashboard if you have the appropriate user permissions to view the dashboard, Flair BI threshold alerts are triggered by conditions you define on the indicator widget that represents a KPI. When a specified threshold condition is met the widget will trigger the alert and send an email, Microsoft teams notifications. In addition, You can share the alerts & reports with other users in your organization 


* Click on the toggle to enable **EDIT** mode. 

     ![enable edit](./images/Visualization_images/enable_edit.png)

* Click on **tools** option

     ![](./images/Visualization_images/tool_click.png)

* Select visualization you want to Schedule Threshold Alert Report. Click on the visualization widget menu and hover over the bell icon for Threshold alert & scheduler icon for the scheduled report.

     ![](./images/scheduler_report/4ScheduledReport.PNG)

* Clicking on the scheduler or bell icon opens a popup which lets you select the email & channel. Both email & Channel have to pre-configured. Email & Channel configuration can be done through "Report Configuration" page in Admin section 

     ![](./images/scheduler_report/7HomeScreen-ReportConfiguration.PNG)

* In the example screenshot below we have 3 configuration options. Email, Microsoft Teams & Jira. If your organisation uses Slack or Skype that can be configured as well. 

* Email Configuration

     ![](./images/scheduler_report/1Email_Config.PNG)

* Microsoft Teams configuration

     ![](./images/scheduler_report/2Teams_Configuration.PNG)

* Jira configuration 

     ![](./images/scheduler_report/3Jira_Configuration.PNG)


* When you click on **Scheduler Threshold Alert Report** icon it opens the Schedule Threshold Alert Report

     ![](./images/scheduler_report/schedulerReportpopupalert.png)

* Schedule Threshold Alert Report popup has the configuration for reports like Channels, Comments, Measure, Compare, Threshold, Frequency, Start Date and End date.





     ![](./images/scheduler_report/5SchedulerUI.PNG)

     ![](./images/scheduler_report/5.1ThresholdSchedule.PNG)

     ![](./images/scheduler_report/6Flair_Insights.PNG)


     ![](./images/scheduler_report/8ReportManagement.PNG)

     ![](./images/scheduler_report/9SchedulerLogs.PNG)

     ![](./images/scheduler_report/10Email.PNG)

     ![](./images/scheduler_report/11TeamsNotification.PNG)

     ![](./images/scheduler_report/12JiraTicket.PNG)

     ![](./images/scheduler_report/13Jiralog.PNG)

     ![](./images/scheduler_report/14Jiraalertnotification.PNG)

     ![](./images/scheduler_report/15Jiraschedulealertnotification.PNG)

            
       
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