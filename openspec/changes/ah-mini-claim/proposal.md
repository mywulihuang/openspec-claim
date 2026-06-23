## Why

意外健康险小额理赔场景中，传统人工审核流程效率低、周期长，无法满足用户对快速理赔的期望。通过构建自动化小额理赔系统，实现从报案、单证上传、自动理算到赔款支付的全流程线上化，提升理赔时效和用户体验。

## What Changes

- 新增意健险小额理赔Web应用，支持投保人在线提交理赔申请、上传单证材料
- 实现自动理算引擎，根据规则自动计算赔付金额，小额案件自动结案
- 提供理赔审核工作台，支持审核人员对大额/异常案件进行人工复核
- 构建理赔进度查询与消息通知能力，投保人可实时追踪理赔状态
- 提供运营后台，支持理算规则配置、案件管理、数据统计等功能

## Capabilities

### New Capabilities
- `claim-submission`: 理赔报案与申请提交，包含出险信息填写、被保人校验、保单关联等
- `document-management`: 单证材料上传、OCR识别、分类存储与管理
- `claim-adjudication`: 自动理算与人工审核，包含理算规则引擎、赔付金额计算、审核流程
- `claim-query`: 理赔进度查询，投保人查看案件状态、理算明细和支付信息
- `notification`: 消息通知，案件状态变更时通过短信/推送等渠道通知用户
- `admin-backend`: 运营管理后台，包含规则配置、案件管理、数据统计、权限控制

### Modified Capabilities

none - no existing capabilities to modify

## Impact

- New standalone web application: frontend, backend, database
- Integrate with insurance core: policy query, insured verification, payment gateway
- Integrate with third-party: OCR service, SMS/notification service
- New database tables: claims, documents, adjudication rules, audit records
