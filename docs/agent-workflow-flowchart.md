# Nova Sonic Agent 工作流程图

## 架构概览

```mermaid
flowchart TB
    subgraph Frontend["🎤 Frontend (Browser)"]
        User["用户语音输入"]
        Mic["麦克风捕获音频<br/>(16kHz LPCM)"]
        Speaker["扬声器播放<br/>(24kHz LPCM)"]
    end

    subgraph Backend["🖥️ Backend (Python)"]
        WS["WebSocket Server"]

        subgraph S2S["S2sSessionManager"]
            AudioQueue["Audio Input Queue"]
            OutputQueue["Output Queue"]
            ProcessTool["processToolUse()"]
        end

        subgraph Integration["SupervisorAgentIntegration"]
            Orchestrator["AgentOrchestrator"]
        end
    end

    subgraph NovaSonic["🔊 Amazon Nova Sonic"]
        ASR["语音识别 (ASR)<br/>Speech → Text"]
        LLM["语言模型推理<br/>理解用户意图"]
        TTS["语音合成 (TTS)<br/>Text → Speech"]
        ToolDecision{"需要调用<br/>工具?"}
    end

    subgraph Agents["🤖 Multi-Agent System (Strands SDK)"]
        Supervisor["SupervisorAgent<br/>(纯路由器)"]

        subgraph Routing["关键词路由"]
            EC2Keywords["EC2关键词:<br/>instance, server, ami..."]
            SSMKeywords["SSM关键词:<br/>ssm, patch, command..."]
            BackupKeywords["Backup关键词:<br/>backup, restore, vault..."]
        end

        EC2Agent["EC2Agent<br/>(Claude 3 Haiku)"]
        SSMAgent["SSMAgent<br/>(Claude 3 Haiku)"]
        BackupAgent["BackupAgent<br/>(Claude 3 Haiku)"]
    end

    subgraph AWS["☁️ AWS Services"]
        EC2["Amazon EC2 API"]
        SSM["AWS Systems Manager API"]
        Backup["AWS Backup API"]
    end

    %% Main Flow
    User -->|"1. 说话"| Mic
    Mic -->|"2. Base64音频"| WS
    WS -->|"3. 音频数据"| AudioQueue
    AudioQueue -->|"4. audioInput事件"| ASR

    ASR -->|"5. 转录文本"| LLM
    LLM --> ToolDecision

    ToolDecision -->|"否: 直接回复"| TTS
    ToolDecision -->|"是: toolUse事件<br/>(supervisorAgent)"| ProcessTool

    ProcessTool -->|"6. query"| Orchestrator
    Orchestrator -->|"7. 路由查询"| Supervisor

    Supervisor --> Routing
    Routing -->|"EC2查询"| EC2Agent
    Routing -->|"SSM查询"| SSMAgent
    Routing -->|"Backup查询"| BackupAgent

    EC2Agent -->|"8. use_aws工具"| EC2
    SSMAgent -->|"8. use_aws工具"| SSM
    BackupAgent -->|"8. use_aws工具"| Backup

    EC2 -->|"9. API响应"| EC2Agent
    SSM -->|"9. API响应"| SSMAgent
    Backup -->|"9. API响应"| BackupAgent

    EC2Agent -->|"10. Agent响应"| Supervisor
    SSMAgent -->|"10. Agent响应"| Supervisor
    BackupAgent -->|"10. Agent响应"| Supervisor

    Supervisor -->|"11. 路由结果"| Orchestrator
    Orchestrator -->|"12. toolResult事件"| ProcessTool
    ProcessTool -->|"13. 工具结果"| LLM

    LLM -->|"14. 生成回复"| TTS
    TTS -->|"15. audioOutput事件"| OutputQueue
    OutputQueue -->|"16. 音频流"| WS
    WS -->|"17. 语音响应"| Speaker

    %% Styling
    style User fill:#e1f5fe
    style NovaSonic fill:#fff3e0
    style Agents fill:#e8f5e9
    style AWS fill:#fce4ec
```

## 详细步骤说明

| 步骤 | 组件 | 操作 |
|------|------|------|
| 1-2 | Frontend | 用户说话 → 麦克风捕获 16kHz LPCM 音频 → Base64 编码 |
| 3-4 | Backend | WebSocket 接收 → 放入 AudioQueue → 发送 audioInput 事件到 Nova Sonic |
| 5 | Nova Sonic | ASR 语音识别 → LLM 理解意图 |
| 6 | Nova Sonic | 判断需要调用 `supervisorAgent` 工具 → 返回 `toolUse` 事件 |
| 7-8 | Agents | SupervisorAgent 根据关键词路由到专业 Agent |
| 9-10 | Specialized Agent | 使用 `use_aws` 工具调用 AWS API |
| 11-12 | Backend | 收集结果 → 发送 `toolResult` 事件回 Nova Sonic |
| 13-14 | Nova Sonic | LLM 处理结果 → TTS 生成语音 |
| 15-17 | Frontend | 接收 24kHz 音频流 → 播放给用户 |

## 核心 Prompt 位置

| 组件 | 文件 | 行号 |
|------|------|------|
| Nova Sonic System Prompt | `backend/src/voice_based_aws_agent/utils/voice_integration/s2s_events.py` | 22-30 |
| Supervisor Routing Prompt | `backend/src/voice_based_aws_agent/agents/supervisor_agent.py` | 57-97 |
| EC2 Agent Prompt | `backend/src/voice_based_aws_agent/agents/ec2_agent.py` | 44-96 |
| SSM Agent Prompt | `backend/src/voice_based_aws_agent/agents/ssm_agent.py` | 45-107 |
| Backup Agent Prompt | `backend/src/voice_based_aws_agent/agents/backup_agent.py` | 45-109 |

## 路由关键词

### EC2Agent
```
ec2, instance, server, vm, virtual machine, compute, ami, security group, vpc
```

### SSMAgent
```
ssm, systems manager, patch, command, document, run command, session manager, parameter store, cloudwatch agent, install, configure
```

### BackupAgent
```
backup, restore, vault, backup plan, backup job, recovery, snapshot
```

## 对话管理配置

| Agent | 窗口大小 | 说明 |
|-------|---------|------|
| Supervisor | 20 条消息 | 仅路由，最小上下文 |
| EC2Agent | 40 条消息 | 需要引用实例状态 |
| SSMAgent | 50 条消息 | 多步骤流程 |
| BackupAgent | 30 条消息 | 备份状态跟踪 |
