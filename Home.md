The purpose of JdbcWrapper is to provide a way to remove the boiler plate code that typically accompanies JDBC related operations. To take an example, consider the following:


`public List<Address> getAddresses() throws SqlException {`
    `List<Address> addresses = new ArrayList<>();`

    `Connection conn = dataSource.getConnection();`

    `String sql = "SELECT * from address";`

    `PreparedStatement ps = null;`
    `ResultSet rs = null;`

    `try {`
        `conn.prepareStatement(sql);`
        `rs = ps.executeQuery();`

        `if (rs.next()) {`
            `Address address = new Address();`
            `address.setId(rs.getLong("id"));`
            `address.setStreet(rs.getString("street"));`
            `...`
        `}`
    `} catch (SqlException sqx) {`
       `throw(sqx);`
    `} finally {`
        `try {`
            `if (rs != null) {`
                `rs.close();`
            `}`
        `} catch (SqlException sqx) {`
        `}`

        `try {`
            `if (ps != null) {`
                `ps.close();`
            `}`
        `} catch (SqlException sqx) {`
        `}`
    `}`
 
    `return addresses;   `
`}`

`}`



