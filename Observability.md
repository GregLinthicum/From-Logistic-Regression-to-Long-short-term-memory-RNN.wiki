[CloudWatch Container Insights](https://aws.amazon.com/blogs/mt/introducing-container-insights-for-amazon-ecs/)

[X-Ray with CloudWatch](https://www.youtube.com/watch?v=Ec-XmCIw9nI)

[Grafana](https://www.youtube.com/watch?v=tuhOdtsvoNY) Grafana's design for caters to analyzing and visualizing metrics such as system CPU, memory, disk and I/O utilization. ... Kibana, on the other hand, runs on top of Elasticsearch and is used primarily for analyzing log messages. Free.

[Splunk]() up to $150 per ingested GB (can get data from Kinesis Firehose)

## Container Observability
AWS:
1. You create an IAM policy to allow your container instances to use the CloudWatch Logs APIs. 
2. Then you must attach that policy to ecsInstanceRole. 
3. Then, you install the CloudWatch agent on your container instances. 

      a. On the Fargate launch type, you view the logs from your containers. 

      b. On the EC2 launch type, you get different logs from your containers in one convenient location. 

            b. 1. If you are not using the Amazon ECS-optimized AMI, you will have to edit the /etc/ecs/ecs.config file and add ECS_AVAILABLE_LOGGING_DRIVERS=["json-file","awslogs"] to specify that the awslogs logging driver is available on the container instance.


 # Above Kubernetes
[Service Mesh - Istio (Nana)](https://www.youtube.com/watch?v=16fgzklcF7Y)
