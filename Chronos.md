# Chronos
Mesos Cluster 위에서 Batch Job을 실행하는 Scheduler. mesos job 실행을 위한 cron이라고 생각하면 된다.[ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) 표준을 기반으로한 Scheduling을 지원한다. Mesos Container 위에서 Command-line 프로그램이나 Docker Container로 Batch Job을 실행시킬 수 있다. HTTP Rest API와 Web UI를 지원한다.  

## 제공 기능
- Interval Scheduling
- Dependency Tracking
- Deferred start
- Worker Scalability

## Job 실행 방식
command-line으로 Job 실행 시 Mesos가 제공하는 [CommandExecutor](http://mesos.apache.org/api/latest/c++/classmesos_1_1internal_1_1CommandExecutor.html) API를 통해 Mesos Container 내부에서 Job을 실행시킨다.

## 대안
- mesos-execute 
- jenkins + jekins-mesos plugin
- Apache Aurora
 - Twitter에서 사용하는 Mesos 상의 Task/Framework 관리 프레임워크. Marathon + Chronos라고 보면 된다. 초기 설치가 어렵고 Web UI가 제공되지 않는게 단점

## 이슈
- dependency 관리가 쓸만하지 못하다는 평이 있다. 제대로 쓰려면 luigi 같은 다른 workflow manager를 사용해야 한다.
- time zone 이슈가 있어 실수할 수 있다.
- mesos container 내에서 job을 실행시킬 이유가 없다면, 딱히 쓸 이유가 없어보인다.

## 요약
- mesos cotainer에서 job을 실행시킬 수 있는 cron + job dependency 관리 가능
- Mesos Container 위에서 Scalable 하게 Job 을 실행할 수 있다는게 강점
 - Docker Container와 같이 쓸 경우 가장 잘 활용할 수 있을듯
- 위 이유가 아니라면 안써도 된다. 분산 프레임워크인만큼 관리가 어렵다.

## 참고
- [Chronos - github](https://github.com/mesos/chronos)
- [Chronos](http://mesos.github.io/chronos/)
