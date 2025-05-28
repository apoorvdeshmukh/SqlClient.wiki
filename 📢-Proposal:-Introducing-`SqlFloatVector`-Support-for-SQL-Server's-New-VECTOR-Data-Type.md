## 📢 Proposal: Introducing `SqlFloatVector` Support for SQL Server's New VECTOR Data Type

**Status**: Proposed  
**Related Documentation**: [VECTOR (Transact-SQL)](https://learn.microsoft.com/en-in/sql/t-sql/data-types/vector-data-type?view=azuresqldb-current&tabs=csharp-sample)

---

### 🎯 Summary

With SQL Server's new support for the `VECTOR` data type, we propose adding first-class support for interacting with it through a new public API: `SqlFloatVector`. This type will be included in the `Microsoft.Data.SqlTypes` namespace in SqlClient.

This proposal introduces:

- A new `SqlFloatVector` class that provides a managed representation of the `VECTOR` SQL type.
- Full support for reading and writing vector values using `SqlParameter`, `SqlDataReader`, `SqlBulkCopy`, and Table-Valued Parameters (TVPs).
- Serialization and deserialization logic that complies with the TDS wire format for `VECTOR`.

---

### 💡 Motivation

The new `VECTOR` type in SQL Server enables machine learning, embedding, and AI scenarios by providing optimized storage for fixed-length float vectors. However, the vector format requires that even `NULL` values maintain metadata such as:

- `ElementCount`
- `ElementType`

Due to these requirements, there is **no direct CLR equivalent** for the SQL Server `VECTOR` type (i.e., no `float[]` mapping). As such, we need to introduce a new structured type—`SqlFloatVector`—to handle this correctly.

---

### ✅ Proposed API Surface

```csharp
public class SqlFloatVector : INullable, ISqlVector
{
    public SqlFloatVector(int length);
    public SqlFloatVector(float[] values);

    public float[] ToArray();
    public override string ToString();

    public bool IsNull { get; }
    public static SqlFloatVector Null { get; }
    public int ElementCount { get; }
}
```

### 🧪 Sample Usage of `SqlFloatVector`

Below are sample code snippets that illustrate how to use `SqlFloatVector` with various ADO.NET operations.

---

#### 📥 Inserting Values into a Table

**Insert non-null vector (explicit `SqlDbType`):**
```csharp
var command = new SqlCommand("INSERT INTO dbo.vectors (id, v) VALUES (@Id, @VectorData)", conn);
command.Parameters.AddWithValue("@Id", 1);

var vectorParam = new SqlParameter("@VectorData", SqlDbTypeExtensions.Vector);
vectorParam.Value = new SqlFloatVector(new float[] { 1.1f, 2.2f, 3.3f });
command.Parameters.Add(vectorParam);

command.ExecuteNonQuery();
```

**Or using AddWithValue**
```csharp
command.Parameters.AddWithValue("@VectorData", new SqlFloatVector(new float[] { 1.1f, 2.2f, 3.3f });
```


**Inserting Null values with preserved metadata:**
```csharp
var command = new SqlCommand("INSERT INTO dbo.vectors (id, v) VALUES (@Id, @VectorData)", conn);
command.Parameters.AddWithValue("@Id", 2);

// Still provide the element count, even for null
var vectorParam = new SqlParameter("@VectorData", SqlDbTypeExtensions.Vector);
vectorParam.Value = new SqlFloatVector(3);  // Null vector with dimension
command.Parameters.Add(vectorParam);

command.ExecuteNonQuery();
```

**Reading Vector Values From Sql Server Table With SqlDataReader.GetSqlFloatVector()**
```csharp
using (SqlDataReader reader = command.ExecuteReader())
{
    while (reader.Read())
    {
        SqlFloatVector vector = reader.GetSqlFloatVector(0);
    }
}
```
**Or using DbDataReader.GetValue()**
```csharp
SqlFloatVectorvector = (SqlFloatVector)reader.GetValue(0);
```

**Using Vectors in StoredProcedure**
```sql
CREATE PROCEDURE CopyVectorParamData
    @InputData vector(3),
    @OutputData vector(3) OUTPUT
AS
BEGIN
    SET @OutputData = @InputData;
END
```
```csharp
var command = new SqlCommand("CopyVectorParamData", conn);
command.CommandType = CommandType.StoredProcedure;

var inputParam = new SqlParameter("@InputData", SqlDbTypeExtensions.Vector)
{
    Value = new SqlFloatVector(new float[] { 4.4f, 5.5f, 6.6f })
};
var outputParam = new SqlParameter("@OutputData", SqlDbTypeExtensions.Vector)
{
    Value = new SqlFloatVector(3), //Declare output parameter for a vector column that accepts only 3 elements
    Direction = ParameterDirection.Output
};

command.Parameters.Add(inputParam);
command.Parameters.Add(outputParam);
command.ExecuteNonQuery();

var result = (SqlFloatVector)outputParam.Value;
Console.WriteLine(string.Join(", ", result.ToArray()));
```
