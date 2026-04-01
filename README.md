# AI Workflow Orchestrator — Step Functions + Bedrock POC

**MG IT Solutions** | Proof of Concept Demo

Production-ready AI agent orchestration using AWS Step Functions and Amazon Bedrock. Submit a business request → Step Functions coordinates multiple AI agents in parallel → results aggregated, validated, and delivered.

## Architecture
```
API Gateway → Step Functions (Express)
    ├── Agent 1: Classification (Bedrock Claude)
    ├── Agent 2: Entity Extraction (Comprehend)
    ├── Agent 3: Summarisation (Bedrock Claude)
    └── Agent 4: Risk Assessment (Bedrock Claude)
             ↓
       Aggregator Lambda (32GB)
             ↓
  DynamoDB (results) + SNS (notifications) + CloudWatch Dashboards
```

## Key Selling Points
1. **Production methodology** — data virtualisation, agent dashboards, bounded use-case loops
2. **80-90% task autonomy** — human review only on low-confidence results (configurable threshold)
3. **AWS-native** — Step Functions + Bedrock — no third-party dependencies
4. **Observable** — every agent step tracked: latency, cost, confidence scores, exception rates
5. **Scales to zero** — Express Workflows charge per state transition, not per hour
6. **Compliance-ready** — CloudWatch Logs IA with PII masking, all data in eu-west-2

## Cost Estimate (5,000 requests/month)
| Component | Monthly Cost |
|-----------|-------------|
| Step Functions (Express) | £4.50 |
| Bedrock Claude (3 agents × 2k tokens) | £45.00 |
| Comprehend | £7.50 |
| Lambda Aggregator (32GB) | £2.50 |
| DynamoDB | £3.00 |
| **Total** | **~£63.50/month** |

## Deployment
```bash
sam build
sam deploy --guided --region eu-west-2
```

---
*Built by MG IT Solutions — AI & Cloud Services, Northampton, UK*
