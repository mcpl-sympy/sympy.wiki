#  Predicate 관련

목표 : 등식, 부등식 등을 Predicate로 구현하고, boolean 연산 및 assumption 모듈의 fact management와 융합.

## Polyadic predicate

`assumptions` 모듈의 `Predicate`를 개편. SymPy의 [#20656](https://github.com/sympy/sympy/pull/20656) PR로 진행중. 
- 현 repo 해당 PR : [#13](https://github.com/mcpl-sympy/sympy/pull/13), [#14](https://github.com/mcpl-sympy/sympy/pull/14), [#15](https://github.com/mcpl-sympy/sympy/pull/15)

## Binary relation

`Q.eq` 등의 구현. Polyadic predicate PR의 후속 PR. 그 밖에도 boolean function의 refine을 가능하게 함.
- 현 repo 해당 PR : [#20](https://github.com/mcpl-sympy/sympy/pull/20), [#21](https://github.com/mcpl-sympy/sympy/pull/21), [#22](https://github.com/mcpl-sympy/sympy/pull/22), [#23](https://github.com/mcpl-sympy/sympy/pull/23), [#24](https://github.com/mcpl-sympy/sympy/pull/24), [#25](https://github.com/mcpl-sympy/sympy/pull/25)


# Algebra 관련

목표 : SymPy의 kind를 기반으로 객체를 수학적으로 분류. Add, Mul, Pow 클래스와 연계해 안정적이고 확장 가능한 연산 체계 구축. (=postprocessor의 제거)


# Map 관련

목표 : 각각의 함수를 Function 클래스의 서브클래스 대신, Map 클래스의 인스턴스로 구현하기. 개략적인 디자인은 Predicate를 참고. 또한 codomain에 해당하는 kind를 바탕으로 함수간의 덧셈, 뺄셈 등을 구현해서 함수공간을 구현하기.

예를 들어, Map 인스턴스의 codomain이 S.Reals라면 codomain에 대응하는 kind는 NumberKind임. 따라서 MatrixKind에 대응하는 codomain을 갖는 map과 곱해지거나 할 수 있음.