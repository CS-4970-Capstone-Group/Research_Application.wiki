Template of functions for the database management system per Python and the sqlite database library. Listed are basic functions concerning CRUD (Create, Read, Update, and Delete). Displayed for the purpose of our group's internal development.

Also refer to: https://www.sqlitetutorial.net/

### Making Connection
`def create_connection(db_file):`
    `conn = None`
    `try:`
        `conn = sqlite3.connect(db_file)`
        `print("successful connection")`
        `print(conn)`
    `except Error as e:`
        `print(e)`
    `return conn`

### Table Creation
`def create_entity(conn, entity):`
    `sql = "CREATE TABLE IF NOT EXISTS " + entity + " (bcg_data_id integer PRIMARY KEY, \`
    `ground_truth integer NOT NULL, subject_id integer NOT NULL, FOREIGN KEY        (subject_id) REFERENCES Persons(id))"`
    `cursor = conn.cursor()`
    `cursor.execute(sql)`
    `conn.commit()`
    `cursor.close()`

### Table Querying
`def retrieve_table(c):`
    `cur = c.cursor()`
    `cur.execute("SELECT * FROM bcg")`
    `rows = cur.fetchall()`
    `cur.close()`
    `for row in rows:`
        `print(row)`

### Table Value Insertion
`def insert_signal(conn, entry):`
    `sql = '''INSERT INTO bcg(person_id, bcg_signal_value)`
            `VALUES(?,?)'''`
    `cursor = conn.cursor()`
    `cursor.execute(sql, entry)`
    `cursor.close()`

### Table Value Updating
`def update_person(conn, person):`
    `sql = '''UPDATE Persons SET age = ? WHERE id = ?'''`
    `cursor = conn.cursor()`
    `cursor.execute(sql, person)`
    `conn.commit()`
    `cursor.close()`

### Table Value Deletion
`def delete_signal(conn, id):`
    `cursor = conn.cursor()`
    `sql = '''DELETE FROM bcg WHERE signal_id = ?'''`
    `cursor.execute(sql, (id,))`
    `conn.commit()`
    `cursor.close()`

### Table Deletion