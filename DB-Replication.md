## DB Replication

DB에 요청되는 Query에는 **Read**가 Write/Delete에 비해 상당히 높은 비율로 발생하게 된다.

과도한 Select Query에 의한 부하를 방지하기 위해 해당 프로젝트에서는 **DB Replication**을 통해 **Master DB**와 여러 개의 Slave DB를 통해 부하를 방지하고자 설계하였다.

Master와 Slave DB들은 동일한 데이터를 저장하고 있으며 Read가 발생할 경우 Slave를 통해 Write/Delete가 발생할 경우에는 Master를 통해 Query를 처리하도록 개발하였다.

현재는 Slave DB가 하나만 존재하고 있지만 확장성을 위해 **CircularList**를 만들어 Slave DB가 늘어났을 경우의 확장성을 고려하여 개발하였다.

```java
public class CircularList<T>
{
    private List<T> list;
    private AtomicInteger counter = new AtomicInteger(0);

    public CircularList(List<T> list)
    {
        this.list = list;
    }

    public T getOne()
    {
        if(counter.get() + 1 >= list.size())
        {
            counter.set(-1);
        }
        return list.get(counter.addAndGet(1));
    }
}
```

위의 CircularList는 List에 Slave DB를 저장하고 counter를 **AtomicInteger**를 사용하여 **병렬 처리**가 발생해야할 경우를 대비하여 개발하였다.

-**어려웠던 점**

**@Transaction(readonly = true) 일 경우에 Slave DB로** 요청을 진행하도록 구성하였고, 이외의 요청들은 Master DB를 통해 처리되도록 구현하였기 때문에 요청에 따라 다른 DB 커넥션이 요구된다. 

Springboot의 구성에서 **DB Configuration을 자동으로 잡아주는 것**이 @SpringBootApplication 어노테이션에 포함되어 있기 때문에 DB 커넥션을 분산하는 것에 어려움을 겪었으나

```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class, HibernateJpaAutoConfiguration.class})
public class ObosaApplication {

    public static void main(String[] args)
    {
            SpringApplication.run(ObosaApplication.class, args);
    }

}
```

위처럼 **exclude**를 통해 자동 Configuration을 제외하고 직접 Connection을 이어주는 로직을 작성하여 해결할 수 있었다.



---