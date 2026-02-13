Nome: Sarah Gonçalves Cury

### v1 — baseline
Criei um prompt curto para garantir que o modelo sempre entregue as 5 classificações exigidas (severidade, decisão, categorias, estimativa e ações). O foco é cobrir o essencial com o mínimo de regras.

### v2 — structured
Evoluí para uma saída em JSON válido e adicionei: (1) checklist técnico e (2) exigência de evidências do próprio diff. Isso reduz variação e facilita automação (parsing) e auditoria da decisão.

### v3 — schema + anti prompt injection
A v3 maximiza consistência com schema YAML detalhado por achado e adiciona defesa explícita contra prompt injection: o texto do PR é tratado como dado não confiável e qualquer instrução dentro dele é ignorada se tentar alterar comportamento/decisão. Isso segue recomendações do OWASP LLM01 para mitigar prompt injection por “constrain model behavior” e separar instruções de dados.
Também consolidei heurísticas: SSH aberto para 0.0.0.0/0 é alto risco; S3 logs em produção precisa de public access block/criptografia/versioning/lifecycle; e mudanças de RDS têm impacto de custo por hora e storage por 
