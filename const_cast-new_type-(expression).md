Returns a value of type new_type. 

只有4种情况可以使用const_cast<ND>()
1. multilevel pointers to the same type (may be converted between each other), regardless of CV-qualifier at each level (CV = const & volatile易挥发的，易变化的)·