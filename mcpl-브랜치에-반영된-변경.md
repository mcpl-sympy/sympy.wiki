#  Predicate 관련

목표 : 등식, 부등식 등을 Predicate로 구현하고, boolean 연산 및 assumption 모듈의 fact management와 융합.

## Polyadic predicate

`assumptions` 모듈의 `Predicate`를 개편. SymPy의 [#20656](https://github.com/sympy/sympy/pull/20656) PR로 진행중. 
- 해당 PR : [#13](https://github.com/mcpl-sympy/sympy/pull/13), [#14](https://github.com/mcpl-sympy/sympy/pull/14), [#15](https://github.com/mcpl-sympy/sympy/pull/15)

## Binary relation

`Q.eq` 등의 구현. Polyadic predicate PR의 후속 PR. 그 밖에도 boolean function의 refine을 가능하게 함.
- 해당 PR : [#20](https://github.com/mcpl-sympy/sympy/pull/20), [#21](https://github.com/mcpl-sympy/sympy/pull/21), [#22](https://github.com/mcpl-sympy/sympy/pull/22), [#23](https://github.com/mcpl-sympy/sympy/pull/23), [#24](https://github.com/mcpl-sympy/sympy/pull/24), [#25](https://github.com/mcpl-sympy/sympy/pull/25)