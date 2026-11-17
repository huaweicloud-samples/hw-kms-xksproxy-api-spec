# XKS Proxy API 规范

> 本文档为华为 KMS 的 XKS Proxy（外部密钥管理器代理）接口规范。

## 目录

- [背景](#背景)
- [高层架构](#高层架构)
- [API 内容类型](#api-内容类型)
- [API 操作](#api-操作)
  - [GetKeyMetadata](#getkeymetadata)
  - [Encrypt](#encrypt)
  - [Decrypt](#decrypt)
  - [GetHealthStatus](#gethealthstatus)
  - [WrappingKey](#wrappingkey)
  - [Import](#import)
- [错误码](#错误码)
- [认证](#认证)
- [XKS-Proxy实现示例](#XKS-Proxy实现示例)
- [附录 A：签名指南](#附录-a签名指南)
- [附录 B：RequestMetadata 字段](#附录-brequestmetadata-字段)
- [附录 C：CDIV 实现指南](#附录-ccdiv-实现指南)

---

## 背景

XKS Proxy（External Key Store Proxy）是华为 KMS 与**外部加密机**之间的代理组件。KMS 侧通过 HTTPS 调用本代理，代理将请求归一化后转发给底层加密机，并承担签名验证、审计与字段格式归一化职责。其核心目的是**屏蔽不同厂商加密机的 API 差异**，为 KMS 提供统一的接口面。

XKS 代理对 KMS 呈现统一接口；密钥材料由客户自有加密机持有，KMS 只存"外壳密钥"与外部密钥唯一标志的关联。加密机中密钥的创建/销毁/元数据变更不在 XKS API 范围内，由加密机原生管理。

---

## 高层架构

```
华为 KMS
  │  HTTPS + HMAC-SHA256 签名（AK/SK）
  ▼
XKS Proxy（本模块，无状态、无数据库）
  │  厂商适配 SPI：XksVendorAdapter
  ▼
外部加密机
```

- **KMS**：发起 XKS 请求的调用方，使用配置在 KMS 侧的 AK/SK 对所有请求签名。
- **XKS Proxy**：本模块。抽象层职责。
- **外部加密机**：密钥材料实际所在地。**仅支持 AES-256 对称密钥**（见各接口说明）。


---

## API 内容类型

所有请求与响应必须是 HTTPS 之上的 JSON，`Content-Type: application/json`。所有请求统一使用 **HTTP POST**。若代理收到针对这些 API 的 GET 请求，应拒绝并返回 405 Method Not Allowed。

### 通用 URI 约定

- 基础前缀：`/kms/xks/v1`
- `externalKeyId`：加密机中密钥的唯一标识。约束：同一 XKS 端点下必须唯一。加密机适配时自行校验唯一标识。
---

## API 操作

| 接口 | HTTP | URI |
|------|------|-----|
| GetKeyMetadata | POST | `/kms/xks/v1/{externalKeyId}/metadata` |
| Encrypt | POST | `/kms/xks/v1/{externalKeyId}/encrypt` |
| Decrypt | POST | `/kms/xks/v1/{externalKeyId}/decrypt` |
| GetHealthStatus | POST | `/kms/xks/v1/health` |
| WrappingKey | POST | `/kms/xks/v1/wrapping-key` |
| Import | POST | `/kms/xks/v1/import` |


### GetKeyMetadata

查询外部密钥的元数据（类型、支持的操作、状态）。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/{externalKeyId}/metadata`

**请求体参数：**

1. **requestMetadata** - 嵌套结构，包含请求元数据（仅用于审计，见[附录 B](#附录-brequestmetadata-字段)）。可选，可传 `{}`。

**请求体语法：**

```json
{
  "requestMetadata": {
    "principalUrn": "string",
    "userId": "string",
    "keyId": "string",
    "kmsOperation": "string",
    "sourceVpc": "string",
    "sourceVpce": "string",
    "requestId": "string"
  }
}
```

**响应体参数：**（以下字段必须存在于响应中）

1. **keyUsage** - 支持的加密操作数组。必须包含 `ENCRYPT`、`DECRYPT`，响应中值不得超过 10 个。
2. **keyStatus** - 密钥状态。支持 `ENABLED`、`DISABLED`。

**成功响应码：** 200

**响应体语法：**

```json
{
  "keyUsage": ["string"],
  "keyStatus": "string"
}
```

**响应体示例：**

```json
{
  "keyUsage": ["ENCRYPT", "DECRYPT"],
  "keyStatus": "ENABLED"
}
```

**调用说明：** KMS 在创建外部密钥（CreateKey）与查询密钥（DescribeKey）时调用本接口；若  `keyStatus ≠ ENABLED`，KMS 侧 CreateKey 将失败。KMS 加解密仅当 KMS 密钥状态与外部密钥状态均为 ENABLED 时才成功。

---

### Encrypt

使用外部密钥对明文执行 AES-GCM 加密。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/{externalKeyId}/encrypt`

**请求体参数：**

1. **requestMetadata** - 嵌套结构，请求元数据（仅审计）。可选。
2. **plaintext** - Base64 编码的明文，提供给加密机加密。**明文严禁被 XKS 代理或加密机记录日志。** 必填。
3. **encryptionAlgorithm** - 加密算法，v1 规范必须为 `AES_GCM`。必填。
4. **additionalAuthenticatedData**（AAD）- Base64 编码的附加认证数据。可选。
5. **ciphertextDataIntegrityValueAlgorithm**（CDIV 算法）- 计算密文完整性校验值的哈希算法，v1 必须为 `SHA_256`。可选。**当请求指定该字段时，响应必须返回 `ciphertextDataIntegrityValue`**。

**请求体语法：**

```json
{
  "requestMetadata": { },
  "plaintext": "string (Base64)",
  "encryptionAlgorithm": "string",
  "additionalAuthenticatedData": "string (Base64)",
  "ciphertextDataIntegrityValueAlgorithm": "string"
}
```

**请求体示例：**（明文为 Base64 编码的 `Hello World!`）

```json
{
  "requestMetadata": {
    "principalUrn": "urn:xxx",
    "kmsOperation": "Encrypt",
    "requestId": "4112f4d6-db54-4af4-ae30-c55a22a8dfae"
  },
  "plaintext": "SGVsbG8gV29ybGQh",
  "encryptionAlgorithm": "AES_GCM",
  "ciphertextDataIntegrityValueAlgorithm": "SHA_256"
}
```

**响应体参数：** `ciphertext`、`initializationVector`、`authenticationTag` 必须存在；`ciphertextDataIntegrityValue` 仅在请求包含对应算法字段时返回。

1. **ciphertext** - Base64 编码的密文。AES-GCM 是流密码，密文长度必须与明文相同。
2. **initializationVector** - Base64 编码的 IV。**长度必须为 12 字节（96 位）**。
3. **authenticationTag** - Base64 编码的认证标签。**大小必须为 16 字节（128 位）**。若加密机把标签拼接在密文后，代理必须拆分后分别返回。
4. **ciphertextDataIntegrityValue** - Base64 编码的哈希值，计算方式见[附录 C](#附录-ccdiv-实现指南)。仅在请求指定 CDIV 算法时返回。

**成功响应码：** 200

**响应体语法：**

```json
{
  "ciphertext": "string (Base64)",
  "initializationVector": "string (Base64)",
  "authenticationTag": "string (Base64)",
  "ciphertextDataIntegrityValue": "string (Base64)"
}
```

**响应体示例：**

```json
{
  "ciphertext": "ghxkK1txeDNn3q8Y",
  "initializationVector": "HMrlRw85cAJUd5Ax",
  "authenticationTag": "vBxN2ncH1oEkR8WVXpmyYQ==",
  "ciphertextDataIntegrityValue": "qHA/ImC9h5HsLRXqCyPmWgYx7tzyoTplzILbP0fPXsc="
}
```

**调用说明：** KMS 调用 Encrypt 的场景：KMS Encrypt、GenerateDataKey、GenerateDataKeyWithoutPlaintext、ReEncrypt（目标密钥在外部密钥空间）。KMS 会将响应所有字段嵌入其返回给调用方的 ciphertextBlob。

---

### Decrypt

使用外部密钥对密文执行 AES-GCM 解密。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/{externalKeyId}/decrypt`

**请求体参数：**

1. **requestMetadata** - 嵌套结构，请求元数据（仅审计）。可选。
2. **ciphertext** - Base64 编码的密文。代理**必须**支持处理 ≤ 4300 字节密文（Base64 后 5736 字符）。必填。
3. **initializationVector** - Base64 编码的 IV，必须与加密时相同。**长度必须为 12 字节**。必填。
4. **authenticationTag** - Base64 编码的认证标签，必须与加密时相同。**大小必须为 16 字节**。必填。
5. **encryptionAlgorithm** - 加密算法，v1 必须为 `AES_GCM`。必填。
6. **additionalAuthenticatedData**（AAD）- Base64 编码，必须与加密时相同。可选。
**请求体语法：**

```json
{
  "requestMetadata": { },
  "ciphertext": "string (Base64)",
  "initializationVector": "string (Base64)",
  "authenticationTag": "string (Base64)",
  "encryptionAlgorithm": "string",
  "additionalAuthenticatedData": "string (Base64)"
}
```

**成功响应码：** 200

**响应体语法：**

```json
{
  "plaintext": "string (Base64)"
}
```

**调用说明：** KMS 调用 Decrypt 的场景：KMS Decrypt、ReEncrypt。`plaintext` 为解密结果，KMS 直接返回给调用方。

---

### GetHealthStatus

检查外部密钥管理器是否可达、可用于加密操作。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/health`

**请求体：** 可为空，或携带 `requestMetadata`。

**成功响应码：** 200

**响应体语法：**

```json
{
  "status": "string",
  "xksProxyFleetSize": 1,
  "xksProxyVendor": "string",
  "xksProxyModel": "string",
  "ekmVendor": "string",
  "ekmFleetDetails": [
    { "id": "string", "model": "string", "healthStatus": "string" }
  ]
}
```

**响应体示例：**

```json
{
  "status": "OK",
  "xksProxyFleetSize": 1,
  "xksProxyVendor": "Sansec",
  "xksProxyModel": "SwxaJCE",
  "ekmVendor": "Sansec",
  "ekmFleetDetails": [
    { "id": "hsm-01", "model": "Sansec", "healthStatus": "OK" }
  ]
}
```

---

### WrappingKey

获取用于保护导入密钥材料的包装公钥（RSA 公钥）。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/wrapping-key`

**请求体参数：**

1. **requestMetadata** - 嵌套结构，包含请求元数据（仅用于审计，见[附录 B](#附录-brequestmetadata-字段)）。可选，可传 `{}`。

**请求体语法：**

```json
{
  "requestMetadata": { }
}
```

**请求体示例：**

```json
{
  "requestMetadata": {
    "principalUrn": "urn:xxx",
    "kmsOperation": "ImportKeyMaterial",
    "requestId": "4112f4d6-db54-4af4-ae30-c55a22a8dfae"
  }
}
```

**响应体参数：**（以下字段必须存在于响应中）

1. **publicKey** - Base64 编码的 RSA 公钥，格式为 X.509 SubjectPublicKeyInfo。KMS 使用该公钥以 **RSA-OAEP-SHA256** 加密待导入的密钥材料。

**成功响应码：** 200

**响应体语法：**

```json
{
  "publicKey": "string (Base64)"
}
```

**响应体示例：**

```json
{
  "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."
}
```

**调用说明：** KMS 在导入外部密钥材料时先调用本接口获取包装公钥，再用该公钥加密密钥材料并调用 [Import](#import)。

---

### Import

将外部密钥材料导入加密机，并返回加密机分配的外部密钥唯一标识。

**HTTP 方法：** POST

**URI：** `/kms/xks/v1/import`

**请求体参数：**

1. **requestMetadata** - 嵌套结构，请求元数据（仅审计）。可选。
2. **keyMaterial** - Base64 编码的密钥材料密文，由 [WrappingKey](#wrappingkey) 返回的公钥经 **RSA-OAEP-SHA256** 加密得到。必填。**代理必须在解包装、导入完成后清零明文密钥材料，且严禁记录日志。**
3. **keySpec** - 密钥规格，v1 固定为 `AES-256`。
4. **keyUsage** - 密钥用途数组。

**请求体语法：**

```json
{
  "requestMetadata": { },
  "keyMaterial": "string (Base64)",
  "keySpec": "string",
  "keyUsage": ["string"]
}
```

**请求体示例：**

```json
{
  "requestMetadata": {
    "principalUrn": "urn:xxx",
    "kmsOperation": "ImportKeyMaterial",
    "requestId": "4112f4d6-db54-4af4-ae30-c55a22a8dfae"
  },
  "keyMaterial": "Q2hlY2tCYXNlNjQ...",
  "keySpec": "AES-256"
}
```

**响应体参数：**（以下字段必须存在于响应中）

1. **externalKeyId** - 导入后由加密机分配的外部密钥唯一标识。后续 GetKeyMetadata、Encrypt、Decrypt 均使用该标识。
2. **keyStatus** - 导入后的密钥状态。支持 `ENABLED`、`DISABLED`。

**成功响应码：** 200

**响应体语法：**

```json
{
  "externalKeyId": "string",
  "keyStatus": "string"
}
```

**响应体示例：**

```json
{
  "externalKeyId": "SYMM10001",
  "keyStatus": "ENABLED"
}
```

**调用说明：** KMS 在导入密钥材料时调用本接口（先调用 [WrappingKey](#wrappingkey) 获取公钥）。代理须用包装私钥解包装 `keyMaterial` 后导入加密机。

---

## 错误码

代理使用标准 HTTP 状态码，并用 HTTP body 区分/补充细节（多种错误可映射到同一 HTTP 400）。错误 body 为 JSON 对象，含 `errorName` 与可选 `errorMessage`：

```json
{
  "errorName": "KeyNotFoundException",
  "errorMessage": "Key not found, externalKeyId: SYMM1"
}
```

### 错误码总表

| HTTP | errorName | 触发场景 | 适用 API |
|------|-----------|----------|----------|
| 400 | `ValidationException` | 请求体非法 JSON；输入参数缺失/格式错误/超限（明细见下） | 全部 |
| 400 | `InvalidStateException` | 密钥状态无效；加解密参数不被 JCE 接受；导入失败 | Encrypt、Decrypt、Import |
| 400 | `InvalidCiphertextException` | 解密失败（密文/IV/tag/AAD 不匹配） | Decrypt |
| 400 | `KeyNotFoundException` | 外部密钥不存在 | GetKeyMetadata、Encrypt、Decrypt |
| 400 | `LimitExceededException` | 对称密钥数量达上限（Sansec：10000） | Import |
| 401 | `AuthenticationFailedException` | AK/SK 签名验证失败；时间戳缺失/超时；Authorization 缺失或格式不符 | 全部 |
| 500 | `InternalException` | HSM 初始化失败、HSM 不可用、健康检查失败、解包装失败、不支持 CDIV 算法等内部错误 | 全部 |
| 500 | （其他未知 errorName） | `mapErrorName` 的 default 分支 | - |

### ValidationException 明细

| 触发点 | 触发条件 |
|--------|----------|
| 通用 | 请求体不是合法 JSON |
| 通用 | 任一 Base64 字段不是合法 Base64 |
| GetKeyMetadata、Encrypt、Decrypt | `externalKeyId` 为空 |
| Encrypt | `encryptionAlgorithm` 缺失，或不为 `AES_GCM` |
| Encrypt | `plaintext` 缺失，或解码后超过 4300 字节 |
| Encrypt | `additionalAuthenticatedData` 解码后超过 1024 字节 |
| Encrypt | `ciphertextDataIntegrityValueAlgorithm` 非空且不为 `SHA_256` |
| Decrypt | `encryptionAlgorithm` 缺失，或不为 `AES_GCM` |
| Decrypt | `ciphertext` 缺失 |
| Decrypt | `initializationVector` 缺失，或解码后不是 12 字节 |
| Decrypt | `authenticationTag` 缺失，或解码后不是 16 字节 |
| Decrypt | `additionalAuthenticatedData` 解码后超过 1024 字节 |
| Import | `keyMaterial` 缺失 |

> 扩展接口适配说明：错误名映射表当前仅覆盖上述 errorName。以下错误名由规范定义但当前实现未使用、也未映射（使用时会落入 HTTP 500），新厂商如需使用须先扩展 `mapErrorName`：`InvalidKeyUsageException`、`AccessDeniedException`、`InvalidUriPathException`、`ThrottlingException`、`UnsupportedOperationException`、`DependencyTimeoutException`。

---

## 认证

KMS 与 XKS Proxy 之间通信必须由 HTTPS 保护，并使用 **HMAC-SHA256** 签名机制。

**签名 Header：**

| Header | 说明 |
|--------|------|
| `host` | 请求 Host，参与签名 |
| `x-sdk-date` | UTC 时间戳，格式 `yyyyMMdd'T'HHmmss'Z'`，与服务器时间偏差须 ≤ `xks-proxy.signature-max-skew-minutes`（默认 15 分钟） |
| `Authorization` | `SDK-HMAC-SHA256 Access={accessKeyId}, SignedHeaders=host;x-sdk-date, Signature={sig}` |

验签失败 → `AuthenticationFailedException`（HTTP 401），但**仍会打印审计日志**（含认证结果字段）。完整签名计算步骤见[附录 A](#附录-a签名指南)。

## XKS Proxy实现示例
参考：https://github.com/huaweicloud-samples/hw-kms-xksproxy-sample

## 附录 A：签名指南

HMAC-SHA256 签名验证流程：

1. **构造请求**：
   - `payloadHash = SHA256Hex(requestBody)`
   - `canonicalHeaders = "host:" + host + "\n" + "x-sdk-date:" + sdkDate + "\n"`
   - `uri = uri.endsWith("/") ? uri : uri + "/"`
   - `canonicalRequest = method + "\n" + uri + "\n" + "\n" + canonicalHeaders + "\n" + "host;x-sdk-date" + "\n" + payloadHash`
2. **构造 StringToSign**：
   - `stringToSign = "SDK-HMAC-SHA256" + "\n" + sdkDate + "\n" + SHA256Hex(canonicalRequest)`
3. **计算签名**：`signature = HMAC-SHA256(secretAccessKey, stringToSign)`
4. **比对**：`Authorization` 头必须以 `SDK-HMAC-SHA256 Access={ak}, SignedHeaders=host;x-sdk-date, Signature=` 开头，其后签名与计算值大小写不敏感比对。

**时间戳校验**：`x-sdk-date` 解析为 UTC 时间，与服务器当前时间偏差（分钟）≤ `maxSkewMinutes`（默认 15，可配置）才通过；解析失败直接返回验签失败。
---

## 附录 B：RequestMetadata 字段

`requestMetadata` 为各接口请求体中的可选嵌套对象，**仅用于审计日志，不参与业务逻辑与授权决策**。各字段与 KMS 侧请求对应关系如下：

| 字段 | 说明 | 审计日志字段 |
|------|------|--------------|
| `principalUrn` | 调用主体标识 | principalUrn |
| `userId` | 用户 ID | userId |
| `keyId` | 涉及的外部密钥 ID | keyId |
| `kmsOperation` | 触发的 KMS API | operation |
| `sourceVpc` | 来源 VPC | sourceVpc |
| `sourceVpce` | 来源 VPC 终端节点 | sourceVpce |
| `requestId` | KMS 请求 ID（用于关联审计） | requestId |

> 字段约定：本规范中 `requestMetadata` 整体为**可选**。

---

## 附录 C：CDIV 实现指南

**定义**：CDIV 是加密响应的完整性校验值。当 Encrypt 请求指定 `ciphertextDataIntegrityValueAlgorithm` 时，响应必须包含 `ciphertextDataIntegrityValue`。KMS 会独立计算并比对，不匹配即向调用方报错。

**标准计算方式**（`||` 表示拼接，缺省字段用空串）：

```
CDIV = Base64( SHA-256( additionalAuthenticatedData || initializationVector || ciphertext || authenticationTag ) )
```
