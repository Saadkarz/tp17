# 🚀 JSON vs XML vs Protobuf Serialization Lab

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Protobuf](https://img.shields.io/badge/Protobuf-4285F4?style=for-the-badge&logo=google&logoColor=white)

> A hands-on comparative analysis of three popular data serialization formats: JSON, XML, and Protocol Buffers.

## 👨‍💻 Author

**Saad Karzouz**

---

## 📋 Overview

This project demonstrates the practical differences between three widely-used serialization formats by encoding the same employee dataset in each format and comparing their file sizes.

### 🎯 Key Results

| Format | Size (bytes) | Efficiency |
|--------|-------------|------------|
| **Protobuf** | 41 | ⭐⭐⭐⭐⭐ Most Compact |
| **JSON** | 127 | ⭐⭐⭐ Moderate |
| **XML** | 224 | ⭐ Verbose |

**Protobuf is 67% smaller than JSON and 81% smaller than XML!** 🎉

---

## 🛠️ Technologies Used

- **Node.js** - JavaScript runtime
- **xml-js** - JSON to XML conversion library
- **protobufjs** - Protocol Buffers implementation for Node.js

---

## 📂 Project Structure

```
json-xml-protobuf-lab/
├── employee.proto      # Protobuf schema definition
├── index.js           # Main serialization script
├── package.json       # Project dependencies
├── data.json         # JSON output (127 bytes)
├── data.xml          # XML output (224 bytes)
└── data.proto        # Protobuf binary output (41 bytes)
```

---

## 🚀 Quick Start

### Prerequisites

- Node.js (v12 or higher)
- npm

### Installation

```bash
# Install dependencies
npm install
```

### Run the Lab

```bash
# Execute the serialization comparison
node index.js
```

### Expected Output

```
Taille de 'data.json' : 127 octets
Taille de 'data.xml'  : 224 octets
Taille de 'data.proto': 41 octets
```

---

## 📊 What This Project Does

1. **Defines a Protobuf Schema** (`employee.proto`)
   - Specifies the structure for Employee and Employees messages
   - Uses efficient binary encoding with field numbers

2. **Creates Employee Data**
   - Three employees: Ali, Kamal, and Amal
   - Each with id, name, and salary fields

3. **Serializes Data in Three Formats**
   - **JSON**: Human-readable text format
   - **XML**: Tag-based markup format
   - **Protobuf**: Compact binary format

4. **Measures and Compares File Sizes**
   - Demonstrates the significant size differences
   - Shows why Protobuf is preferred for high-performance systems

---

## 🔍 Technical Deep Dive

### Protobuf Schema (employee.proto)

```protobuf
syntax = "proto3";

message Employee {
  int32 id = 1;
  string name = 2;
  int32 salary = 3;
}

message Employees {
  repeated Employee employee = 1;
}
```

### Why Protobuf is Smaller

- **Binary encoding** instead of text
- **Field numbers** instead of field names in the serialized data
- **Optimized data structures** for common types
- **No redundant markup** (unlike XML tags)

---

## 🎓 Learning Objectives

After completing this lab, you'll understand how to:

✅ Create a minimal Node.js project for serialization testing  
✅ Use `JSON.stringify` to generate JSON files  
✅ Use `xml-js` to create XML from JavaScript objects  
✅ Define a Protobuf schema in a `.proto` file  
✅ Use `protobufjs` to encode data in binary Protobuf format  
✅ Compare file sizes across different serialization formats  

---

## 💡 Use Cases

### When to Use Each Format

**JSON** 🟢
- Web APIs and REST services
- Configuration files
- Human-readable data interchange

**XML** 🟡
- Enterprise systems (SOAP, legacy systems)
- Document-oriented data
- When schema validation is critical

**Protobuf** 🔵
- gRPC microservices
- High-performance systems
- Low-latency requirements
- Mobile applications (bandwidth-sensitive)

---

## 📚 Dependencies

```json
{
  "xml-js": "^1.6.11",
  "protobufjs": "^7.2.5"
}
```

---


## 🌟 Conclusion

This lab clearly demonstrates why **Protocol Buffers** is the serialization format of choice for modern distributed systems, particularly in gRPC-based architectures. The dramatic size reduction translates to:

- **Faster network transmission**
- **Lower bandwidth costs**
- **Reduced latency**
- **Better mobile performance**

While JSON and XML remain valuable for their human-readability and widespread support, Protobuf excels where performance is critical.

---

**Built with ❤️ by Saad Karzouz**
