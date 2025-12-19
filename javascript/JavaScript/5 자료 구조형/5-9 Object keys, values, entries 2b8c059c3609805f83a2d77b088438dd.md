# 5-9 Object.keys, values, entries

순회에 관해 알아보자

운회에 필요한 메서드

map.keys(), map.values(), map.entries()에 대해 알아봄!

이 메서드들은 포괄적인 용도로 만들어짐 → 메서드 저굥ㅇ할 자료구조는 일련의 합의를 준수해야함커스텀 자료구조를 대상으로 순회를 해야 한다면 이 메서드들을 쓰지 못하고 직접 메서드를 구현해야 함

keys(), values(),entries()  사용가능한 자료 구조

Map, Set, Array

일반 객체에도 순회 관련 메서드가 있긴 한데 keys(), values(),entries() 와는 문법에 차이가 있다.

## Object.keys, values,entries

일반 객체엔 다음과 같은 메서드 사용 가능함

| Object.keys(obj) | 객체의 키만 담은 배열을 반환 |
| --- | --- |
| Object.values(obj) | 객체의 값만 담은 배열을 반환 |
| Object.entries(obj) | [키, 값] 쌍을 담은 배열을 반환 |

Map, Set, Array 전용 메서드와 일반 객체용 메서드의 차이 (맵기준)

1. obj.keys() 가 아닌 Object.keys(obj)를 호출한다.

문법이 다른 이유 유연성. 자바스크립트에선 복잡한 자료구조 전체가 객체에 기반
객체 data에 자체적으로 data.values()라는 메서드를 구현해 사용하는 경우가 있을 수 있다.                  커스텀 메서드를 구현한 상태라도 Object.values(data)같은 형태로 메서드를 호출 가능 커스텀 메서드 and 내장 메거드 둘다 가능

1. 메서드 Object.*를 호출하면 iterable 객체가 아닌 객체의 한 종류인 배열이 반환된다는 점

찐(배열)을 반환한다. 이유 → 하위 호환성

## 객체 변환하기

객체엔 map, filter같은 배열 전용 메서드를 사용할 수 없다.

but Object.entries와 Object.fromEntries를 순차적으로 적용하면 객체에도 배열 전용 메서드 가능

방법

1. Object.entries(obj)를 사용해 객체의 키값 쌍이 요소인 배열을 얻는다
2.  1. 에서 만든 배열에 map등의 배열전용 메서드를 적용
3.  2. 에서 반환된 배열에 Object.fromEntries(array)를 적용 배열을 다시 객체로