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

# Development Process

1. Setup Database Environment

2. Create Spring Boot project using Spring Initializer

3. Get list of employees

4. Get single employee by ID

5. Add a new employee

6. Update an existing employee

7. Delete an existing employee


