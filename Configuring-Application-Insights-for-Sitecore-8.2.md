Follow below procedure to configure Application Insights for Sitecore 8.2

* Create Application Insight(AI) service over Azure and get **Instrumentationkey** from properties blade under AI service (https://www.screencast.com/t/jMF2RUp8L)
* Install Nuget Package **Microsoft.ApplicationInsights.Web version 2.1.0** to your Sitecore Website
* Copy **Sitecore.Cloud.ApplicationInsights.config** to **App_Config\Include\zzz\** directory
* Copy **Sitecore.Cloud.ApplicationInsights.dll** to **bin** directory
* Add connection string to **App_Config\ConnectionStrings.config** file **<add name="appinsights.instrumentationkey" connectionString="xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx" />** and update your InstrumentationKey accordingly

Run you website and monitor it through Application Insights over Azure :)

