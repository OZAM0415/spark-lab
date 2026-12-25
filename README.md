# Spark Lab

Apache Spark의 핵심 개념과 내부 동작 원리를 이해하기 위한 개인 실습 저장소.

## 학습 목표

- DataFrame API와 구조적 데이터 처리 이해
- Spark의 논리적·물리적 실행 계획 분석
- 분산 데이터 처리 및 자원 관리 이해
- 데이터 처리 성능 최적화
- 배치 및 스트리밍 데이터 파이프라인 구축

## 학습 환경

- Apache Spark 4.3.0
- PySpark
- Hadoop HDFS 3.5.0
- Spark Standalone Cluster (3 Workers)
- Docker
- Ubuntu

## 디렉터리 구조

| 디렉터리 | 설명 |
|---|---|
| dataframe/ | DataFrame, Row, Column, Schema, 데이터 타입 |
| execution-plan/ | Catalyst, 논리적·물리적 실행 계획 |
| datasets/ | 실습용 데이터 |

학습 진행에 따라 새로운 디렉터리를 추가한다.

## 학습 방법

1. 교재를 읽고 핵심 개념을 이해한다.
2. 실습 코드를 직접 작성한다.
3. 실행 결과를 예측하고 실제 결과와 비교한다.
4. 실행 계획 및 Spark UI를 통해 내부 동작을 분석한다.
5. 데이터와 실행 조건을 변경하여 동작 차이를 확인한다.
6. 학습한 개념과 추가 지식을 Notion에 정리한다.

## 참고 자료

- 스파크 완벽 가이드 (O'Reilly)
- [Apache Spark 공식 문서](https://spark.apache.org/docs/)
- [PySpark API 레퍼런스](https://spark.apache.org/docs/latest/api/python/)

## 실습 작성 원칙

- 각 실습 파일은 독립적으로 실행할 수 있도록 작성한다.
- 코드의 간결성과 이해하기 쉬운 구조를 우선한다.
- 새로운 기술을 도입할 때는 사용 목적과 동작 원리를 파악한다.
- 불필요한 추상화나 과도한 설계를 지양한다.
- 단순한 API 사용법보다 내부 동작을 이해하는 데 집중한다.
