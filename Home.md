**如何能够准确的计算手机GPS的打点路线**

##里程算法计算##

###单点过滤


>过滤1、去燥（把所有能直接判断出的不合法的点位直接过滤掉)

```
- (BOOL)filterWithFeature:(CLLocation *)model {
   //定位精度<150(经验值)
    if (model.horizontalAccuracy <= 200.f &&
        model.speed >=0 &&
        [model.timestamp timeIntervalSince1970] > 0) {
        return YES;
    } else {
        return NO;
    }
}
```

>过滤2、(案例1，西安司机作弊，插入了一些异常点,所以把不在服务时间区间内的点过滤掉)

```
- (BOOL)filterWithServerTime:(CLLocation *)pointModel
          withOrderInfoModel:(UCARDetermineOrderInfoModel *)orderModel {
    
    NSTimeInterval timeStamp = [pointModel.timestamp timeIntervalSince1970] * 1000;
    
    if (timeStamp >= orderModel.startServerTime &&
        timeStamp <= orderModel.endServerTime) {
        return YES;
    } else {
        return NO;
    }
}
```

>过滤3、大速度点过滤（点单速度大于最大配置速度的点过滤掉）

```
- (BOOL)filterWithThreshold:(CLLocation *)pointModel {
    if ((pointModel.speed * 3.6) >= self.configure.driftSpeed) {
        return NO;
    } else {
        return YES;
    }
}
```


###起点与终点筛选

>关于上车点

但是对于有作弊行为的司机，这个算法会存在问题，(比如：一开始把点位甩到了机场，然后开始服务的时候，这个开始服务的点位可能是在机场,但是实际不在机场)所以，这里需要修正补上下车地址的算法，针对**仅仅针对立即用车**的订单，我这里把预估的上车地址作为最为第一个一定可靠的基准点，然后利用宝福的reliability来过滤掉所有不可靠的点位；

>关于下车点

因为下车的位置不确定，而且可能存在刷单问题，所有这里用最后的一个可靠点作为有效点

###里程计算







