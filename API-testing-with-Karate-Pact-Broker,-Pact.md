
Before you dive:

![9 kinds of API ](https://media.licdn.com/dms/image/v2/D4D22AQG9u8TQajQUSw/feedshare-shrink_2048_1536/feedshare-shrink_2048_1536/0/1726470604950?e=1729123200&v=beta&t=lkSXAOXD_TZC6I5VScix3aO9s1j4KTVCuI84uTyesBY) [.. API Testing](https://www.linkedin.com/feed/update/urn:li:activity:7241342574160998402?utm_source=share&utm_medium=member_desktop)



Remember:
**As a general rule, creating the contract by hand - that is, manually crafting a JSON document according to the pact specification - is an anti-pattern in Pact.**

Meaning, you really need to rely on writing Test Cases in Pact and letting Pact issue automatically generated JSON file.
Otherwise you expose your work to end up as a deprecated version of JSON Pact, that requires manual corrections upon every version change.


[Contract testing with Pact, Pact Broker and ChatGPT ( OpenAI ).pdf part #1](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/Contract%20testing%20with%20Pact%2C%20Pact%20Broker%20and%20ChatGPT-%20Greg.pdf)

[Contract testing with Pact, Pact Broker and ChatGPT ( OpenAI ).pdf part #2](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/Client%20Driven%20Contract%20Testing%20with%20Pact%20Broker%20-%20Greg%20p.2.pdf)

[CODE: ChatGPT_generated_Masker_customised004.py](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/ChatGPT_generated_Masker_customised004.py)

[DATA in:  JSON (Contract (line 107-to-145) ](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/article_regex_demo.json)

[DATA out: JSON article_regex_demo-REGEX-ized.json](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/article_regex_demo-REGEX-ized.json)

[Remove-Duplicated-JSON.py](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/Remove-Duplicated-JSON.py)


# IntelliJ + Java + Gradle + Pact Broker on local Windows 10 Pro ( 2024-01 )
Make sure that you have Windows 10 Pro ( might cost you $100 to upgrade from Home) , or Windows 11.

1. Download **Community** version of IDEA [IntelliJ IDEA](https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows&code=IIC), install it.

2. Download Desktop Docker [Docker Desktop 4.26.1](https://docs.docker.com/desktop/install/windows-install/)

3. From DOS CMD, or from PowerShell run 'netstat' to get initial idea about ports used already

4. In windows search type Docker. This will start a docker. Takes a minute or so.

5. From DOS CMD, or from PowerShell run 'docker version'.  Expect something like the output below:

PS C:\Users\Greg> docker version
Client:
 Cloud integration: v1.0.35+desktop.5
 Version:           24.0.7
 API version:       1.43
 Go version:        go1.20.10
 Git commit:        afdd53b
 Built:             Thu Oct 26 09:08:44 2023
 OS/Arch:           windows/amd64
 Context:           default

Server: Docker Desktop 4.26.1 (131620)
 Engine:
  Version:          24.0.7
  API version:      1.43 (minimum version 1.12)
  Go version:       go1.20.10
  Git commit:       311b9ff
  Built:            Thu Oct 26 09:08:02 2023
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.6.25
  GitCommit:        d8f198a4ed8892c764191ef7b3b06d8a2eeb5c7f
 runc:
  Version:          1.1.10
  GitCommit:        v1.1.10-0-g18a0cb0
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
PS C:\Users\Greg>

6. Download the third party ready sample project from a [reputable source on GitHub](https://github.com/lovishpahwa/thoughtworks-geeknight-contract-testing.git)

7. In CMD cd to where your project is.  run docker compose : >docker-compose -f docker-compose-pactbroker.yml up

8. At this time you should be able to see the container in the Docker:
   ![ThoughtWorks Container is UP](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/ThoughtWorks%20Container%20is%20running.JPG)

9. Open InteliJ, select existing project and navigate to the set of directories you downloaded from GitHub

10. Gradle might complain that JDK is not installed on your machine ( mine was pretty virgin ). Navigate to Oracle distributions of Java JDK and download [JDK Development Kit 21.0.1 downloads](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)



# JetBrains Rider + C# + Pact Broker + netcoreapp3.1 + Microsoft.NET.Test.Sdk16.6.0 ( 2024-01 )

[PactFoundation example](https://github.com/pact-foundation/pact-workshop-dotnet-core-v1)

[DevMentors video](https://www.youtube.com/watch?v=vhlH5NyNbjA&t=15s) accompanied by this [GitHub](https://github.com/devmentors/Pacco); be aware that DevMentors implemented and promote here the library they created, [Pactify](https://github.com/snatch-dev/Pactify), that is declaratively, creating the same pacts as Pact itself. 

1. Assuming docker already installed. Start docker itself

2. Start composing dockers by running '**docker-compose**' command for each yml file in the folder **Pacco-master/compose**

Some compositions might fail. you need to debug. But overall they work for me. Looks something like that: 
[docker-compose](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Docker-compose%20screenshot_1.JPG)

![docker-compose](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Docker-compose%20screenshot_1.JPG)

![Many but not all services run](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/A%20number%20but%20not%20all%20Docker%20Images%20were%20created%2C%20some%20started%20but%20not%20all.JPG)




# Karate

Karate provides the true writing test scenarios in **Gherkin**. I mean, contrary to what you do in other frameworks, that is write code in Java, C# or whatever language of your choice and only invoke your functions from Gherkin lines ( that improves readability, but only readability) , in Karate you actually do NOT code to implement Gherkin. In Karate you use a second layer of keywords ( yellow in VSCode), specialized in API testing, but already implemented for you. This approach falls into category of **DSL, Domain Specific Language**. You are not locked. Karate DSL can be extended.

[Karate DLS complete reference](https://github.com/karatelabs/karate) 

![Karate DLS Gherkin and standard test result report](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/VSCode_syntax_highlighter%2Bindividual_runs%2Bstd_report.JPG)


[I do not hesitate to recommend this course](https://www.udemy.com/share/103A4s3@PITY-fZ0B9XOeDoZIpg1DN2tbWhaSLyk1Dtm-BgSiwedWVOAhFTFweDxU0P7eRwH8Q==/) Performance tests are recommended to be performed by [Gatling](https://gatling.io/docs/gatling/reference/current/core/injection/#open-model) 

The instructor dives into Docker and Performance testing with Gatling -- [mvn clean test-compile gatling:test](https://github.com/karatelabs/karate/tree/master/karate-gatling)  -- just my cheat sheet for syntax. Note as well, that karate is polyglotal, as most modern Frameworks; that is one can directly invoke JS or Java functions directly from Gherkin, but as well via plugins Karate project can benefit from other languages, for example from Scala when integrated with Gatling.

![Gatling sample run](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Gatling%20only%20after%20-mvn%20clean%20test-compile%20gatling~test.JPG)
```
        inject( atOnceUsers(1),
          nothingFor(8 seconds),
          constantUsersPerSec(4) during (20 seconds),
          nothingFor(8 seconds),
          constantUsersPerSec(5) during (20 seconds),
          nothingFor(8 seconds),
          rampUsersPerSec(1) to 10 during (30 seconds),
          nothingFor(15 seconds),
          rampUsersPerSec(1) to 15 during (120 seconds),
          nothingFor(15 seconds),
          constantUsersPerSec(1) during (5 seconds)
        ).protocols(protocol)
```

Multiple ramping schedules within one **performance test** execution allow to quickly diagnose dependencies between number of users, user activity velocity and non-failure abilities of the server under test.

![Response times vs. status ](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Number%20of%20responses%20per%20second%20and%20Delay%20vs%20Pass-FAIL.JPG)


# Shift Left - Pipelines - GitOPS  - CI/CD, Recommended Pipelines for [DevOps Quality Engineering](https://en.wikipedia.org/wiki/Quality_engineering)

The term “Shift Left” was first coined by Dan Ashby in 2011.

Not even 9 minutes to do build, deploy, test

![not even 9 minutes to do it all](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Disposable%20environments%20-%20only%208.7%20minutes%20to%20do%20all%20this.JPG)


### Recent activities


- [Shift Left, DevOps Workflows, Quality Engineering (certif)](https://www.udemy.com/certificate/UC-ac500733-3d97-4d9c-9852-98d65ab76ad3/)

- [DevSecOps: OWSAP scanners, linters, Bard Genaratibe AI in Testing (certif)](https://www.udemy.com/certificate/UC-7f8f0f16-8178-4632-85b6-50028bfbde53)



### Kubernetes


Lesson #188 Running Kubernetes Cluster on Desktop PC
![Lesson #188 Running Kubernetes Cluster on Desktop PC](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_188_Runing_Kubernetes_on_the_Desktop.JPG)


Lesson #191 got access via Cluster's Load Balancer IP
![Lesson #191 got access via Cluster's Load Balancer IP](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_191_got_acces_via_Cluster's_Load_Balancer_IP.JPG)


Lesson #199 Declarative deployment from deployment.yaml file
![Lesson #199 Declarative deployment from deployment.yaml file](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_199_Declarative%20deployment%20from%20deployment.yaml%20file.JPG)


Lesson #234 splitting a Pod into two Pods_within the same_Cluster
![Lesson #234 splitting a Pod into two Pods_within the same_Cluster](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_234_splitting_a_Pod_to_two_Pods_within_the_same_Cluster.JPG)


Lesson #234 new external IP requested from the Minikube and POSTMAN is happy
![Lesson #234 new external IP requested from the Minikube and POSTMAN is happy](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_234_new_external_IP_requested-from_minikube_and_POSTMAN_is_happy.JPG)

Lesson 237 React application runs in the Docker, still not in the Minicube
![Lesson 237 React application runs in the Docker, still not in the Minicube](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Lesson_237_React%20application%20runs%20in%20the%20Docker%3B%20still%20not%20in%20the%20Minicube.JPG)
..



- [Kubernetes (in progress)](https://www.udemy.com/course/docker-kubernetes-the-practical-guide/)
