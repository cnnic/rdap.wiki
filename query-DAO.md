Every DAO implementation shoud implementated from QueryDao class.

![DAO](https://raw.githubusercontent.com/forumbyr/rdap/master/doc/image/classdiagram/classdiagram-dao.png)

QueryDao has two methods:

1. T query(QueryParam queryParam)
Query model object.

1. List<T> queryAsInnerObjects(Long outerObjectId, ModelType outerModelType)
Query model object list, as nested models of other model.