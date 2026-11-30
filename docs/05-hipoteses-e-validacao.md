# 🔬 Hipóteses, limites e plano de validação

## 🧭 Como classificar afirmações

Cada informação do projeto deve receber uma categoria:

- **Fonte primária de criador:** observação ou relato publicado pelo próprio criador.
- **Fonte secundária:** compilação, fórum ou artigo que resume relatos de terceiros.
- **Evidência científica:** estudo publicado com método e resultados identificáveis.
- **Hipótese:** explicação plausível ainda não testada no cruzamento em questão.
- **Especulação:** afirmação sem dados suficientes; não deve orientar decisões de manejo.
- **Resultado GullyFish:** dado produzido pelo próprio projeto, com pedigree e protocolo registrados.

## 🧬 Regra de Haldane

A regra de Haldane descreve uma tendência geral: quando um dos sexos de híbridos interespecíficos é ausente, raro ou estéril, esse tende a ser o sexo heterogamético.

Ela não autoriza concluir automaticamente que todo macho Golly/Muppy será estéril, que toda fêmea será fértil, ou que os sistemas sexuais dos parentais são idênticos. O sistema de determinação sexual pode variar entre espécies e linhagens de poecilídeos.

Aplicação no projeto: registrar sexo, maturação e fertilidade de cada híbrido e tratar a regra como hipótese explicativa, não como diagnóstico individual.

Referências:
- [Orr (1997) — Haldane's Rule](https://www.annualreviews.org/content/journals/10.1146/annurev.ecolsys.28.1.195)
- [100 years of Haldane's rule (2022)](https://onlinelibrary.wiley.com/doi/10.1111/jeb.14112)

## 🌱 Armazenamento de esperma e controle de paternidade

A capacidade de fêmeas de Guppy armazenarem esperma por meses é documentada. A duração exata varia e os dados disponíveis não justificam transformar “6–8 meses” em regra universal para toda Molly ou todo poeciliídeo.

O projeto deve registrar a história reprodutiva das fêmeas e usar isolamento anterior à maturidade sempre que possível. A criação conjunta desde juvenis pode contribuir para familiaridade comportamental, mas seu benefício específico para cruzamentos interespecíficos precisa ser observado, não presumido.

Referências:
- [Gasparini & Evans — Female sperm storage in guppies](https://pubmed.ncbi.nlm.nih.gov/32614995/)
- [Long-term sperm storage in Poeciliopsis gracilis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12410990/)
- [Aral & Şahin (2016)](https://dergipark.org.tr/en/pub/jadfa/article/564988)

## 🧪 Hipóteses do Google IA que exigem teste

| Hipótese | Como avaliar | O que não concluir antecipadamente |
|---|---|---|
| Coabitação juvenil favorece familiaridade | Comparar observações comportamentais em grupos com histórico conhecido | Não garante fecundação |
| Proporção 1:3 ou 1:4 melhora cortejo | Registrar cortejos, agressão, acasalamentos e resultados em grupos controlados | Não é proporção universal |
| Espécie-ponte reduz incompatibilidade | Revisão filogenética e literatura específica antes de qualquer teste | Não inferir por nome ou aparência |
| Linhas paralelas ajudam a manter diversidade | Pedigree, número de reprodutores e comparação entre famílias | Cruzar linhas não garante heterose |
| 26,5 °C e salinidade leve melhoram embriões | Comparação controlada apenas se parâmetros forem seguros para os parentais | Não atribuir melhora à genética |
| DHA/EPA e astaxantina melhoram reprodução | Dieta completa e comparação nutricional responsável | Não prometer reversão de esterilidade |
| Seleção por saúde melhora a linha | Acompanhar saúde e fertilidade dos descendentes | Não selecionar apenas por estética |

## 🚫 Alegações numéricas a não reutilizar sem fonte

As seguintes afirmações apareceram na resposta do Google IA, mas não vieram acompanhadas de evidência verificável:

- 95% dos embriões F2 morreriam ou seriam estéreis.
- Uma em cada 30 fêmeas seria uma “super-reprodutora”.
- Seriam necessários 15–20 aquários.
- A salinidade de 3 g/L reduziria a demanda energética embrionária e aumentaria a fertilidade.
- Espécies específicas citadas como pontes genéticas seriam comprovadamente intermediárias.
- A maioria dos machos F1 teria esterilidade ou gonopódio malformado.

Esses números e mecanismos não devem aparecer em documentação futura como fatos. Podem ser reavaliados se surgirem estudos ou dados de criação bem documentados.

## 📒 Registro de dados e reprodutibilidade

Para cada cruzamento, manter:

- identificador único de cada peixe;
- espécie e linhagem declaradas;
- origem e data de aquisição;
- histórico de exposição a machos;
- tanque e composição do grupo;
- parâmetros de água e datas das medições;
- alimentação;
- comportamento observado;
- datas de acasalamento, gestação e parto;
- quantidade de alevinos e sobrevivência;
- desenvolvimento sexual;
- testes de fertilidade e pedigree;
- fotos e vídeos datados;
- desvios do protocolo e intercorrências.

Uma planilha por família e uma ficha por cruzamento ajudam a impedir que descendentes de origem incerta sejam incorporados à linhagem experimental.

## 🌉 Hipótese das espécies-ponte: revisão técnica

A ideia de usar espécies intermediárias pode ser formalizada como um grafo dirigido de compatibilidade. Porém, uma aresta só conta como caminho de introgressão quando há transmissão demonstrada de DNA nuclear e descendência reprodutivamente viável. Uma interação espermatozoide–óvulo que apenas ativa ginogênese não satisfaz esse critério.

### O que a literatura permite dizer

| Táxon ou par | Evidência relevante | Interpretação correta |
|---|---|---|
| *P. reticulata* ↔ *P. wingei* | Híbridos F1 e F2 produzidos/estudados em laboratório | Compatibilidade conhecida no ramo próximo ao Guppy; não demonstra compatibilidade com Mollienesia |
| *P. orri* / *P. salvatoris* / *P. mexicana* | Estudos multilocus colocam os nomes em um complexo taxonômico próximo; não há monofilia recíproca clara de *P. orri* e *P. salvatoris* | Candidatos para mapear diversidade dentro do ramo Molly; não são ponte para Guppy |
| *P. velifera* × *P. sphenops* | Hibridização experimental; muitos híbridos relatados como inférteis | Compatibilidade inicial não equivale a introgressão sustentável |
| *P. mexicana* × *P. latipinna* | Origem híbrida de *P. formosa* e evidência de introgressão histórica; preprint de 2026 relata híbridos experimentais majoritariamente sexuais e férteis | Evidência importante dentro do grupo Molly; o preprint deve continuar identificado como não revisado por pares |
| *P. formosa* × machos heteroespecíficos | Ginogênese; esperma pode ativar desenvolvimento com exclusão usual do genoma paterno | Compatibilidade de ativação não é transmissão normal do genoma do macho |
| *P. reticulata* → *P. formosa* | Literatura sobre ginogênese compila o Guppy entre os doadores de esperma capazes de desencadear desenvolvimento | Não usar como prova de descendente com DNA nuclear Guppy |

### Requisitos para chamar uma espécie de ponte genética

1. **Identidade taxonômica:** a espécie e a população precisam estar identificadas; nomes comerciais como “Molly” não bastam.
2. **Direção do cruzamento:** macho A × fêmea B e macho B × fêmea A são hipóteses separadas.
3. **Hibridização nuclear:** marcadores nucleares diagnósticos precisam confirmar contribuição dos dois parentais. DNA mitocondrial isolado informa principalmente a linhagem materna e não comprova sozinho um híbrido nuclear.
4. **Fertilidade:** a descendência precisa produzir gametas funcionais e descendentes; gonopódio ou aparência intermediária não provam fertilidade.
5. **Introgressão:** a ancestralidade do doador precisa aparecer nos descendentes de retrocruzamento, de preferência em múltiplos loci nucleares.
6. **Persistência:** a rota precisa continuar em mais de uma geração sem depender de uma interação ginogenética que exclua o genoma do doador.

### Níveis de evidência para arestas no mapa

- **P — parentesco filogenético:** relação inferida por filogenia; não indica cruzabilidade.
- **C — comportamento:** cortejo ou cópula observados; fertilização ainda não demonstrada.
- **A — ativação gamética:** espermatozoide desencadeia desenvolvimento, mas o genoma paterno é excluído na reprodução normal.
- **H — híbrido confirmado:** descendente com contribuição nuclear dos dois parentais.
- **V — viabilidade:** descendente sobrevive até estágio definido; isso não prova fertilidade.
- **F — fertilidade demonstrada:** híbrido produz descendentes em cruzamento controlado.
- **I — introgressão demonstrada:** alelos/segmentos nucleares de uma linhagem são detectados em gerações posteriores.
- **S — persistência:** linhagem mantém reprodução própria por gerações documentadas.

Não converter automaticamente P em H, A em H, H em F, nem F em S.

### Nota sobre o preprint de 2026

O manuscrito *Ancestral gene flow shaped the singular origin of the Amazon molly* descreve cruzamentos experimentais entre *P. mexicana* e *P. latipinna*, com híbridos e retrocruzamentos majoritariamente viáveis e sexuais, além de sinais históricos de introgressão. O registro no PMC identifica o texto como preprint ainda não revisado por pares. É uma pista relevante e atual, mas deve ser citado com essa qualificação até existir publicação revisada ou replicação independente.

### Desenho de validação e qualidade dos dados

- Manter cada direção de cruzamento, população e família em registros separados.
- Definir antes do estudo o que contará como sucesso: nascimento, sobrevivência, maturidade, fertilidade ou introgressão são endpoints diferentes.
- Usar controles de parentagem e histórico sexual conhecido; fêmeas de poecilídeos podem armazenar esperma.
- Tratar família/ninhada e casal como unidades de replicação; muitos irmãos da mesma ninhada não equivalem a muitas repetições independentes.
- Não misturar indivíduos de tanques ou linhagens com pedigree incerto.
- Se zero sucessos ocorrerem em n tentativas realmente independentes, uma aproximação conhecida como regra de três sugere que o limite superior de 95% para a taxa de sucesso ainda pode ser perto de 3/n. Zero sucessos em amostra pequena não demonstra impossibilidade biológica.
- Para conclusões genéticas, priorizar colaboração com laboratório capaz de fazer genotipagem nuclear; ploidia e citogenética podem ser úteis quando houver suspeita de poliploidia ou alterações meióticas.
- Registrar resultados negativos, perdas, deformidades e intercorrências; publicar somente cruzamentos bem-sucedidos gera viés de sobrevivência.

Nenhuma hipótese de ponte justifica expor peixes a cruzamentos repetidos, condições inadequadas ou gestação de risco. Identificação correta, capacidade real de alojamento, quarentena, biossegurança e bem-estar precedem qualquer objetivo de linhagem.

## 📚 Bibliografia de referência

1. Emeraldking Aquatics. [Interesting offspring](https://www.emeraldking-aquatics.com/interesting-offspring).
2. Balloon Mollies. [Muppies and Gollies](https://balloonmollies.com/breed/muppy).
3. Ornamental Fish Trade Association (OATA). [How to look after guppies and mollies](https://ornamentalfish.org/what-we-do/advice-information/care-sheets/caresheets-tropical-freshwater-fish/how-to-look-after-guppies-and-mollies/).
4. [Long-Term Sperm Storage in a Superfetatious Live-Bearing Fish](https://pmc.ncbi.nlm.nih.gov/articles/PMC12410990/).
5. Gasparini & Evans. [Female sperm storage mediates post-copulatory costs and benefits of ejaculate anticipatory plasticity in the guppy](https://pubmed.ncbi.nlm.nih.gov/32614995/).
6. Aral & Şahin (2016). [Sperm storage and sperm reserve usage in female guppy](https://dergipark.org.tr/en/pub/jadfa/article/564988).
7. Orr (1997). [Haldane's Rule](https://www.annualreviews.org/content/journals/10.1146/annurev.ecolsys.28.1.195).
8. [100 years of Haldane's rule (2022)](https://onlinelibrary.wiley.com/doi/10.1111/jeb.14112).
9. OATA. [Care standards for guppies and mollies](https://ornamentalfish.org/what-we-do/advice-information/care-sheets/caresheets-tropical-freshwater-fish/how-to-look-after-guppies-and-mollies/).
10. [Phylogeny and biogeography of *Poecilia* (2016)](https://pubmed.ncbi.nlm.nih.gov/27129899/).
11. Vila-Pouca et al. (2022). [The effect of experimental hybridization on cognition and brain anatomy](https://onlinelibrary.wiley.com/doi/10.1111/evo.14644).
12. [Assessing Species Boundaries in the *Poecilia sphenops* Species Complex](https://pmc.ncbi.nlm.nih.gov/articles/4388586/).
13. George & Pandian (1997). [Interspecific hybridization in poeciliids](https://pubmed.ncbi.nlm.nih.gov/9357168/).
14. Kittell et al. (2017). [Wild-caught Hybrids Between Sailfin and Shortfin Mollies](https://hidrobiologica.izt.uam.mx/index.php/revHidro/article/view/1058).
15. Janko et al. (2023). [Sperm-dependent asexual species and their role in ecology and evolution](https://pmc.ncbi.nlm.nih.gov/articles/PMC10534198/).
16. [Sperm specificity and potential paternal effects in gynogenesis in the Amazon Molly](https://pmc.ncbi.nlm.nih.gov/articles/PMC10629382/).
17. Lampert & Schartl (2008). [The origin and evolution of a unisexual hybrid: *Poecilia formosa*](https://pmc.ncbi.nlm.nih.gov/articles/PMC2606734/).
18. Berbel-Filho et al. (2026, preprint; not peer-reviewed). [Ancestral gene flow shaped the singular origin of the Amazon molly](https://pmc.ncbi.nlm.nih.gov/articles/PMC13345241/).
19. Scherer et al. (2026). [Paternal effects without paternity?](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0328962).
