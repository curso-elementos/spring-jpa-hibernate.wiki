Bienvenidos!

```java
@Transactional
public interface DAOMensaje extends CrudRepository<Mensaje,Long> {
    public List<Mensaje> findByTitulo(String titulo);
}
```
