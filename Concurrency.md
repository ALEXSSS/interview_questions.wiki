## 1) When variable will be immediately visible other threads 
x Initializing an object reference from a static initializer;

x Storing a reference to it into a volatile field or AtomicReference ;

x Storing a reference to it into a final field of a properly constructed object;

x Storing a reference to it into a field that is properly guarded by a lock.

about final(It's because of Java Memory Model (JMM))

Essentially, when you declare object field as final you need to initialize it in object's constructor and then final field won't change it's value. And JMM promises that after ctor is finished any thread will see the same (correct) value of final field. So, you won't need to use explicit synchronization, such as synchronize or Lock to allow all threads to see correct value of final field.

Static initializers are executed by the JVM at class initialization time; because of internal synchronization in the JVM, this mechanism is guaranteed to safely publish any objects initialized in this way[JLS 12.4.2].

## 2)When does a thread die?
All threads that are not daemon threads have died, either by returning from the call to the run method or by throwing an exception that propagates beyond the run method.

## 3)Is blocking synchronized method interruptible?
NO ,but below is the best way to achieve what you wanted to do!

```public class Foo {
    private final  Lock lock  = new ReentrantLock();
    public void bar() throws InterruptedException {
        lock.lockInterruptibly();
        try {
          // Do stuff
        }finally {
           lock.unlock()
        }
    }
}```


## 4) Good tutorial about locks
https://tproger.ru/translations/java8-concurrency-tutorial-2/