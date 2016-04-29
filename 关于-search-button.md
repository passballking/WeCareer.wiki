Angularjs 自带 two-way binding， 所以其实 search 搜索框里写了什么controller 会同步得到，不需要 click

这里的click 的 button 就添加了一个 ng-click 然后让它再次赋值，用新的被赋值的值作为搜索值。只是起到一个 click 之后才有结果 的效果，没有实际作用