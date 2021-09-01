## Welcome to the Red-Black-Tree wiki!

In this realisation I have initial class (_Node_) and one main class (_RedBlackTree_). There is a couple of side notes that I wanted to point out in case of misunderstanding. In the _Node_ class I have `__init__` with following parameters: **_value_** (which is a value that we will be inserting in our tree), **_black_** (which is a color of our node, initially it is in the _False_ position because every new node have to be red color), **_left_tree_**, **_right_tree_**, **_parent_tree_**, **_is_left_child_**.

The `parent_tree` parameter is pointing to the parent of our current node, like this _child -> parent_ (it is very convenient to have pointer to parent node to check it's sibling node color). The `is_left_child` parameter helps us to determine whether node is on the left side of the tree or is on the right side of the tree. To be honest, series of videos of this guy (https://www.youtube.com/watch?v=nMExd4DthdA&list=PLpPXw4zFa0uKKhaSz87IowJnOTzh9tiBk&index=66) helped me a lot to properly understand how red-black-tree have to be structured.


***
## Добро пожаловать на вики по Красно-Черным Деревьям!
В этой реализации у меня есть начальный класс (_Node_) и один главный класс (_RedBlackTree_). Есть пару моментов, которые я хотел бы прояснить, чтобы не возникало путаницы. В классе _Node_ у меня есть метод `__init__` со следующими параметрами: **_value_** (то есть значение, которое мы будем вставлять в наше дерево), **_black_** (то есть цвет нашего узла, изначально этот параметр стоит в позиции _False_, так как каждый новый узел, который мы вставляем в наше дерево должен быть красного цвета), **_left_tree_**, **_right_tree_**, **_parent_tree_**, **_is_left_child_**. 


Параметр `parent_tree` указывает на нашего родителя нашего текущего узла, примерно так: родитель указывает на наш текущий узел, а у нашего текущего узла есть указатель на нашего родителя (на самом деле это очень удобно иметь указатель на нашего родителя, чтобы проверять цвет его соседнего элемента к примеру). Параметр `is_left_child` позволяет нам определить каким по отношению к нашему родителю является текущий узел, то есть по какую сторону от нашего родителя мы находимся, слева или справа. Если честно, мне очень помогли серии видео этого профессора (https://www.youtube.com/watch?v=nMExd4DthdA&list=PLpPXw4zFa0uKKhaSz87IowJnOTzh9tiBk&index=66) (для тех кто хорошо дружит с английским).






