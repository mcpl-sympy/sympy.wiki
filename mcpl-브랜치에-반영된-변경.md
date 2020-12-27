1. Polyadic predicate: `assumptions` 모듈의 `Predicate`를 개편. SymPy의 [#20656](https://github.com/sympy/sympy/pull/20656) PR로 진행중. 
    - 해당 PR : [#13](https://github.com/mcpl-sympy/sympy/pull/13), [#14](https://github.com/mcpl-sympy/sympy/pull/14), [#15](https://github.com/mcpl-sympy/sympy/pull/15)

2. SymPy 함수들이 mcplsympy의 `AppliedBinaryRelation`을 인자로 받을 수 있도록 함. (주의!) 이 변경은 SymPy측에 제안하지 않았지만, 너무 유용하기 때문에 먼저 반영했음. 추후 SymPy측에 `AppliedBinaryRelation`이 받아들여지면 알맞게 수정해 제안할 것. 그리고 만일 SymPy 함수를 object로 바꾸는 데 성공한다면 디자인 변경이 가해질 수 있음.
    - 해당 PR : [#16](https://github.com/mcpl-sympy/sympy/pull/16), [#17](https://github.com/mcpl-sympy/sympy/pull/17), [#18](https://github.com/mcpl-sympy/sympy/pull/18)