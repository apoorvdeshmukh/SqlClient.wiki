**Status**: Proposed  
**Related Documentation**: [VECTOR (Transact-SQL)](https://learn.microsoft.com/en-in/sql/t-sql/data-types/vector-data-type?view=azuresqldb-current&tabs=csharp-sample)

---

### 🎯 Summary

With SQL Server's new support for the `VECTOR` data type, we propose adding first-class support for interacting with it through a new public API: `SqlVectorFloat32`. This type will be included in the `Microsoft.Data.SqlTypes` namespace in SqlClient.

This proposal introduces:

- Support for CLR type float[] for representation of the `VECTOR` SQL type for `FLOAT32`.
- Full support for reading and writing vector values using `SqlParameter`, `SqlDataReader` and `SqlBulkCopy` with float[] datatype.
- Serialization and deserialization logic that complies with the TDS wire format for `VECTOR`.

---

### 💡 Motivation

The new `VECTOR` type in SQL Server enables machine learning, embedding, and AI scenarios by providing optimized storage for fixed-length float vectors. 

---

### 🧪 Getting started with vector datatype using float[]

Below are sample code snippets that illustrate how to use `float[] data` with various ADO.NET operations.

---

#### 📥 Inserting Values into a Table

**Insert non-null vector (explicit `SqlDbType`):**
```csharp
var command = new SqlCommand("INSERT INTO dbo.vectors (id, v) VALUES (@Id, @VectorData)", conn);
command.Parameters.AddWithValue("@Id", 1);

var vectorParam = new SqlParameter("@VectorData", SqlDbTypeExtensions.Vector);
vectorParam.Value = new float[] { 1.1f, 2.2f, 3.3f };
command.Parameters.Add(vectorParam);

command.ExecuteNonQuery();
```
**Or using**
```csharp
var vectorParam = new SqlParameter("@VectorData", new float[] { 1.1f, 2.2f, 3.3f });
```

**Or using AddWithValue**
```csharp
command.Parameters.AddWithValue("@VectorData", new float[] { 1.1f, 2.2f, 3.3f };
```


**Inserting Null values:**
```csharp
var command = new SqlCommand("INSERT INTO dbo.vectors (id, v) VALUES (@Id, @VectorData)", conn);
command.Parameters.AddWithValue("@Id", 2);
var vectorParam = new SqlParameter("@VectorData", SqlDbTypeExtensions.Vector);
vectorParam.Value = DBNull.Value;
command.Parameters.Add(vectorParam);
command.ExecuteNonQuery();
```

**Reading Vector Values From Sql Server Table With SqlDataReader.GetFieldType<float[]>()**
```csharp
using (SqlDataReader reader = command.ExecuteReader())
{
    while (reader.Read())
    {
        float[] vector = reader.GetFieldValue<float[]>(0);
    }
}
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
    Value = new float[] { 4.4f, 5.5f, 6.6f }
};
var outputParam = new SqlParameter("@OutputData", SqlDbTypeExtensions.Vector)
{
    Value = new SqlVectorFloat32(3), //Declare output parameter for a vector column that accepts only 3 elements
    Direction = ParameterDirection.Output
};

command.Parameters.Add(inputParam);
command.Parameters.Add(outputParam);
command.ExecuteNonQuery();

var result = (SqlVectorFloat32)outputParam.Value;
Console.WriteLine(string.Join(", ", result.ToArray()));
```
**⚠️ Note:** It is recommended to use SqlVectorFloat32 class to specify stored procedure parameters especially the output parameters as mentioned above.