## 集合命名

集合命名统一以`s`结尾，不允许以`List`、`Map`、`Set`结尾标识集合类型。

    this.states = {};
    this.children = [];

## 控件成员

控件成员（含`属性`与`方法`）不允许使用下划线`_`开头命名，标识私有。私有成员应通过`@private`或`@protected`注释标识。

    /**
     * 内部索引
     *
     * @private
     */
    this.innerIndex = {};
