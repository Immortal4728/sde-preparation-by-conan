# 🎯 Exercises 04 — JPA, N+1 & `@Transactional`

> Solve before checking [Solutions](./solutions/04-jpa-tx-solutions.md).

1. **Spot 3 Production Bugs in This Checkout Method:**
   ```java
   @Service
   public class CheckoutService {
       @Transactional
       public void placeOrder(Long userId) throws IOException {
           Order o = orderRepo.save(new Order(userId));
           stripeHttpClient.chargeCard(userId); // Takes ~2.5 seconds!
           if (!inventoryOk()) throw new IOException("Out of stock");
       }
   }
   ```
2. **Pagination + N+1 Trap:** You run `@Query("SELECT o FROM Order o JOIN FETCH o.items") Page<Order> findAllWithItems(Pageable p);` on 1,000,000 rows and see Hibernate log `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory`! Why is this dangerous and how do you fix it?

