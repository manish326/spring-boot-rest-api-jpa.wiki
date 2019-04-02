# Benefit of JPA
By having a standard API, you are not locked to vendor's implementation.
Maintain portable, flexible code.

# Comparing JPA to native Hibernate methods

**Action   --->   Native Hibernate Method/JPA Method**

Create/Save new Entity  -->  session.save(..)/entityManager.persist(..)

Retrieve entity by Id  --> session.get(..) or session.load(..) / entityManager.find(..)

Retrieve list of entities --> sesion.createQuery(..) / entityManager.createQuery(..)

Save/Update entity --> session.saveOrUpdate(..) / entityManager.merge(..)

Delete entity --> session.delete(..) / entityManager.remove(..)


