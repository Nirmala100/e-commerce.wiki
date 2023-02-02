Roles:
 Admin
 User
  Customer
  Store Manager

table name:user_detail
1. Long id
2. String userId
3. String firstName
4. String middleName
5. String lastName
6. String Address(to do: Zip Code, Country...)
8. Date DoB

table name: user_login
1. Long id
2. String userId(F.K)
3. String userName
4. String email
5. String password
6. DateTime createdAt
7. DateTime lastLogin
8. boolean isActive
9. String roleId(F.K)

table name: user_roles
1. Long id
2. String roleName
3. String description
