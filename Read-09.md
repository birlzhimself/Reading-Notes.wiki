# Class 09

## What is Traffic Mirroring?
Traffic Mirroring is a feature that allows you to copy network traffic from one or more sources and send it to a destination for analysis. With Traffic Mirroring, you can capture and monitor network traffic without interrupting the flow of data. This can be useful for a variety of purposes, such as security monitoring, troubleshooting, and performance analysis.

## Why Traffic Mirroring matters?
Traffic Mirroring is important because it allows you to gain visibility into the network traffic that is flowing through your environment. This can help you detect and investigate security incidents, identify performance issues, and troubleshoot problems. By analysing network traffic, you can gain insights into how your applications and services are performing, and how they are interacting with other systems.

## Logs and Monitoring
Logs and Monitoring are essential components of any IT environment. Logs provide a record of events that occur in your environment, while monitoring allows you to track the performance and availability of your systems. By collecting and analysing logs and monitoring data, you can detect issues before they become critical, and take action to prevent downtime or other problems.

## How to capture network traffic? SPAN vs TAP
There are two main methods for capturing network traffic: SPAN (Switched Port Analyzer) and TAP (Test Access Point).

![image](https://user-images.githubusercontent.com/122793759/224134884-49782f1f-6cfb-4d7a-95ef-d4a174e95cbd.png)

![image](https://user-images.githubusercontent.com/122793759/224134918-0c6cd86c-6ce3-4733-834d-bb1dd944e061.png)

SPAN involves configuring a switch to mirror traffic from one or more ports to a designated monitoring port. This allows you to capture network traffic without disrupting the flow of data. SPAN is often used for monitoring and troubleshooting purposes, as it allows you to analyse traffic without affecting production traffic.

TAP involves physically tapping into the network to capture traffic. A TAP device sits between two network devices and copies traffic as it passes through. TAP is often used for security and compliance purposes, as it provides an unobtrusive way to monitor traffic and ensure that all data is being captured. However, TAP devices can be expensive and require more setup time than SPAN.

Overall, the choice between SPAN and TAP depends on your specific requirements and budget. Both methods can be effective for capturing network traffic, and it's important to choose the one that best meets your needs.

### Links Provided:

## Reading
[How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

## Videos
[Logs and Monitoring](https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/)