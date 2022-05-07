https://docs.python.org/zh-cn/3/library/itertools.html

### product('ABCD', repeat=2)
	
`AA AB AC AD BA BB BC BD CA CB CC CD DA DB DC DD`

包含自己的所有组合

### permutations('ABCD', 2)

`AB AC AD BA BC BD CA CB CD DA DB DC`

排除自己的所有组合

### combinations('ABCD', 2)

`AB AC AD BC BD CD`

排除自己的向后组合

### combinations_with_replacement('ABCD', 2)
	

`AA AB AC AD BB BC BD CC CD DD`

不排除自己的向后组合