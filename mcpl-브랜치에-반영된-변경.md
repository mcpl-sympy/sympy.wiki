현 repo의 PR 링크가 걸리지 않은 내용은 아직 반영되지 않았으며 구상 중인 사항이다. SymPy master 브랜치에 반영되면 여기서 삭제할 것.

#  Predicate 관련

목표 : 등식, 부등식 등을 Predicate로 구현하고, boolean 연산 및 assumption 모듈의 fact management와 융합.

## Polyadic predicate

`assumptions` 모듈의 `Predicate`를 개편. SymPy의 [#20656](https://github.com/sympy/sympy/pull/20656) PR로 진행중. 원본 브랜치 [polyadic_predicate](https://github.com/JSS95/sympy/tree/polyadic_predicate).
- 현 repo 해당 PR : [#13](https://github.com/mcpl-sympy/sympy/pull/13), [#14](https://github.com/mcpl-sympy/sympy/pull/14), [#15](https://github.com/mcpl-sympy/sympy/pull/15)

## Binary relation

Polyadic predicate PR의 후속 PR. `Q.eq` 등의 구현. 그 밖에도 boolean function의 refine을 가능하게 함. 원본 브랜치 [binrel_complete](https://github.com/JSS95/sympy/tree/binrel_complete)이며, 여러 PR로 쪼개어 SymPy에 반영할 예정.
- 현 repo 해당 PR : [#20](https://github.com/mcpl-sympy/sympy/pull/20), [#21](https://github.com/mcpl-sympy/sympy/pull/21), [#22](https://github.com/mcpl-sympy/sympy/pull/22), [#23](https://github.com/mcpl-sympy/sympy/pull/23), [#24](https://github.com/mcpl-sympy/sympy/pull/24), [#25](https://github.com/mcpl-sympy/sympy/pull/25)


# Algebra 관련

목표 : SymPy의 kind를 기반으로 객체를 수학적으로 분류. Add, Mul, Pow 클래스와 연계해 안정적이고 확장 가능한 연산 체계 구축. (=postprocessor의 제거)

## Kind dispatcher

오브젝트의 연산 결과가 어떤 kind를 가질지 결정하는 dispatcher 구현. `Mul.kind` 역시 구현함. SymPy의 PR [#20659](https://github.com/sympy/sympy/pull/20659)로 진행중. 원본 브랜치 [assocop_kind].(https://github.com/JSS95/sympy/tree/assocop_kind)
- 현 repo 해당 PR : [#26](https://github.com/mcpl-sympy/sympy/pull/26)

## add, mul, pow

모든 종류의 argument에 대해 적합한 대수 연산을 수행해 주는 함수. 1.7 버전에는 클래스 기반 multipledispatch로 구현되어 있으나, 1.8에 도입된 kind 시스템을 기반으로 동작하도록 변경함. Kind dispatcher의 후속 PR.
- 현 repo 해당 PR : [#27](https://github.com/mcpl-sympy/sympy/pull/27)

# Map 관련

목표 : 각각의 함수를 Function 클래스의 서브클래스 대신, Map 클래스의 인스턴스로 구현하기. 개략적인 디자인은 Predicate를 참고. 또한 codomain에 해당하는 kind를 바탕으로 함수간의 덧셈, 뺄셈 등을 구현해서 함수공간을 구현하기.

예를 들어, Map 인스턴스의 codomain이 S.Reals라면 codomain에 대응하는 kind는 NumberKind임. 따라서 MatrixKind에 대응하는 codomain을 갖는 map과 곱해지거나 할 수 있음.

또한 미분, 적분 등의 연산 역시 Map 기반으로 새롭게 구현되어야 할 것이다. 현재 Derivative 클래스는 "f(x,y)를 x로 미분"이라는 expression 기반 미분을 구현하고 있는데, 이를 Map 기반의 미분은 "f를 0번째 argument로 미분" 과 같은 형식이 될 것임.


# NDimArray 관련

matrices 모듈의 MatExpr처럼, ArrayExpr 클래스를 기반으로 ArrayAdd 등 다양한 클래스를 만들기.

주의 : ArrayMul 클래스는 스칼라와 array간의 곱셈만을 다루어야 함. Array에는 행렬곱에 대응하는 곱셈은 없으며 텐서곱과 축약만이 있음을 주의. 내적, 외적, double dot product등은 텐서곱과 축약만을 이용해 나타낼 수 있으므로 array 관점에서는 굳이 클래스를 구현할 필요가 없을 듯 함.

또, inner product와 dot product 구분에 주의. Inner product는 bilinear form이므로, vector 관점에서는 dot product가 inner product이지만 dyad 관점에서는 double dot product가 inner product임.


# Diffgeom 관련

Diffgeom 모듈을 개선하기. Diffgeom 모듈에서는 함수간의 연산이 symbol과 rcall을 이용해 편법으로 구현되어 있는데, 이것은 반드시 개선되어야 함. Map간의 연산을 기반으로 함수간의 연산을 구현하고, 내적, 외적 double dot product 등을 구현하기. 텐서 미적분 또한 이 모듈에서 구현되어야 함.


# 그 후?

Diffgeom 개선까지 끝나면 유체역학에 필요한 모든 개념은 다 구현되었을 것이다. FEniCS의 UFL과의 연계 또한 어렵지 않게 가능할 것임. 그 후에도 (수학적 흥미로) 구현을 생각해 본 주제는 위상수학 및 해석학 구현 (`Q.compact` 같은 predicate를 구현하면 멋질 것임), 미분방정식 개선 등이 있으나 자세한 계획은 세운 바 없다.