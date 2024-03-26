## example

functions

```c++
#include <iostream>
#include <pybind11/pybind11.h>
namespace py = pybind11;

int add(int i, int j) {
  return i+j;
}

int add2(int i, int j) {
  return i+j;
}

PYBIND11_MODULE(ilab_mt_sdk_binding_python, m) {
  m.doc() = "pybind11 example plugin";
  m.def("add", &add, "A function that adds two numbers");

  m.def("add2", &add2, "A function that adds 2 numbers", py::arg("i")=1, py::arg("j")=1);
}

```