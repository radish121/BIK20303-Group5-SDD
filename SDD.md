# Process Design Language (PDL)

# 1. Login and Role Management
BEGIN
INPUT username, password
SEARCH user account using username
IF user account exists AND password is valid THEN
CHECK user role
IF user role = "Staff" THEN
DISPLAY Sales Screen
ELSE IF user role = "Owner" THEN
DISPLAY Owner Dashboard
END IF
ELSE
DISPLAY "Invalid username or password"
END IF
END
