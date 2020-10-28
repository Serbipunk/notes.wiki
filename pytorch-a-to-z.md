## presision

`torch.set_printoptions(precision=10)`

## sequential

```
A sequential container.
    Modules will be added to it in the order they are passed in the constructor. 模块被集合加入其中，作为constructor的输入
    Alternatively, an ordered dict of modules can also be passed in. 这种模式之外，ordered dict也可以作为输入

```

## bmm


## randn

```
randn(...)
    randn(*sizes, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False) -> Tensor
    
    Returns a tensor filled with random numbers from **a normal distribution
    with mean `0` and variance `1` (also called the standard normal
    distribution).**
```

## grid_sample

grid_sample(input, grid, mode='bilinear', padding_mode='zeros')


warped_cloth = F.grid_sample(c, grid, padding_mode='border')



