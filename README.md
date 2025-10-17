# 2400032182--EMin1-lab-exam
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>User List</title>
</head>
<body>
  <h2>Users List</h2>
  <p id="message">Loading users...</p>
  <ul id="userList"></ul>

  <script>
    const message = document.getElementById("message");
    const userList = document.getElementById("userList");

    // Fetch users using fetch API
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(response => {
        if (!response.ok) {
          throw new Error("Network response was not ok");
        }
        return response.json();
      })
      .then(users => {
        message.textContent = ""; // clear loading message
        users.forEach(user => {
          const li = document.createElement("li");
          li.innerHTML = `<strong>${user.name}</strong><br>${user.email}<br>${user.phone}`;
          userList.appendChild(li);
        });
      })
      .catch(error => {
        message.textContent = "Failed to fetch users.";
        console.error(error);
      });
  </script>
</body>
</html>
