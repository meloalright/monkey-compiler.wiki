Repo: [https://github.com/kitasuke/monkey-go](kitasuke/monkey-go)

```shell
$ go test ./vm -v
$ go test ./vm -v -run TestArrayLiterals
```

```go
func TestArrayLiterals(t *testing.T) {
	tests := []vmTestCase{
		{"[]", []int{}},
		{"[1, 2, 3]", []int{1, 2, 3}},
		{"[1 + 2, 3 * 4, 5 + 6]", []int{3, 12, 11}},
	}

	runVmTests(t, tests)
}
```

```shell
go test ./vm -v -run TestArrayLiterals
=== RUN   TestArrayLiterals
    vm_test.go:120: hey &{0000 OpArray 0
        0003 OpPop
         []}
    vm_test.go:120: hey &{0000 OpConstant 0
        0003 OpConstant 1
        0006 OpConstant 2
        0009 OpArray 3
        0012 OpPop
         [%!s(*object.Integer=&{1}) %!s(*object.Integer=&{2}) %!s(*object.Integer=&{3})]}
    vm_test.go:120: hey &{0000 OpConstant 0
        0003 OpConstant 1
        0006 OpAdd
        0007 OpConstant 2
        0010 OpConstant 3
        0013 OpMul
        0014 OpConstant 4
        0017 OpConstant 5
        0020 OpAdd
        0021 OpArray 3
        0024 OpPop
         [%!s(*object.Integer=&{1}) %!s(*object.Integer=&{2}) %!s(*object.Integer=&{3}) %!s(*object.Integer=&{4}) %!s(*object.Integer=&{5}) %!s(*object.Integer=&{6})]}
--- PASS: TestArrayLiterals (0.00s)
PASS
ok      github.com/kitasuke/monkey-go/vm        (cached)
```