# Ethernet QCA8386/PPE e fontes ImmortalWrt — RN02, 2026-10-05

## O que foi publicado e puxado?

### Takeaway
Há avanço real em código de Ethernet QCA8386 e offload PPE sobre Linux 6.18, maior que apenas o patch 0376. A árvore pública examinada ainda não contém perfil Xiaomi BE6500/RN02, portanto não fornece uma imagem instalável identificada para nossa placa.

### Cited Findings
- Checkout independente em `/tmp/rn02-research-20261005-viking`, branch `owrt`, HEAD `debb526453d79ad5a605ab340500bba50fafd201`, commit de 2026-10-02 22:52:32 +0800, assunto `update qualcommax`. Clone shallow/sparse trouxe `target/linux/qualcommbe`, `package/kernel`, `package/firmware`, `package/boot`; nenhuma mudança no baseline local ou no roteador. [Commit](https://github.com/VIKINGYFY/immortalwrt/commit/debb526453d79ad5a605ab340500bba50fafd201).
- Os perfis ipq53xx publicados nesse HEAD são Ubiquiti U7 Pro XGS, GL.iNet GL-BE6500, Xiaomi BE3600 Pro wired p5/p8 e JDCloud RE-CS-08. Pesquisa por RN02 e Xiaomi BE6500 no target e nos firmwares não encontrou perfil correspondente. GL-BE6500 é produto GL.iNet: o nome BE6500 não torna sua imagem compatível. [Perfis fixados](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/image/ipq53xx.mk).
- O anúncio do próprio VIKING_YFY em 02/10, 22:41, atualizado 22:43, alega BE6500 com PPE e cerca de 110 MB disponíveis com Wi-Fi. O texto público ainda diz firmware não disponibilizado e fonte na branch OWRT ainda não enviada; links/recursos aparecem atrás de login/resposta. Leitura foi obtida por Jina; web.run não conseguiu abrir. Não tivemos acesso aos recursos ocultos, nem verificamos benchmark ou firmware. [Anúncio original](https://www.right.com.cn/forum/thread-8491748-1-1.html).
- O mesmo anúncio chama a CPU de 5312 a 1,1 GHz. Isso não substitui a identificação da família DT `qcom,ipq5332-ap-mi01.2`/`qcom,ipq5332` do RN02 local; nome comercial do SKU e compatible DT podem divergir. [Anúncio](https://www.right.com.cn/forum/thread-8491748-1-1.html); [DT compatible local](../../port-intel/intel/dt-compatible.txt).
- O DTS que efetivamente ativa QCA8386 no target é JDCloud RE-CS-08. A API de commits identifica alteração mais recente desse DTS em `ebb11a857426edbfdef37226d84a1d0f56ccb36a` de 27/09; a implementação 0629 também teve refresh em setembro. Datas nos cabeçalhos de patches não devem ser confundidas com data de publicação da árvore. [DTS](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/dts/ipq5332-re-cs-08.dts); [commit DTS](https://github.com/VIKINGYFY/immortalwrt/commit/ebb11a857426edbfdef37226d84a1d0f56ccb36a); [refresh 17/09](https://github.com/VIKINGYFY/immortalwrt/commit/e06b66f1d589800c6fe71fc4de0b473659507d94).

### Inferences
- A publicação torna plausível existir trabalho RN02 privado do autor; não comprova que o código específico esteja no HEAD baixado, que use nosso layout A/B ou que a instalação seja recuperável.
- Já há referência de implementação adequada a Linux 6.18. Não precisamos assumir que a única opção Ethernet é portar toda a pilha proprietária QSDK, mas a integração RN02 segue necessária.

### Gaps
- Sem firmware RN02 público verificável, hash, receitas de instalação/reversão, log completo de boot e teste sustentado do anúncio.
- A presença do DTS JDCloud mostra integração de código para essa placa, não constitui certificação de estabilidade de produção nem teste RN02 independente.

## O que os patches realmente implementam?

### Takeaway
A série cobre acesso MDIO/MHT, reset/clocks, PHY/PCS a 2,5 Gb/s, DSA e virtual ports PPE. O patch de nome “athtag experiment” é hoje diagnóstico somente leitura, mas patches posteriores já programam ATH e offload: ler o primeiro isoladamente daria uma conclusão errada.

### Cited Findings
- `0376`: reconhece QCA8386 no qca8k, usa janela MHT MDIO para registradores, evita o caminho de gerenciamento Ethernet dos switches antigos, anuncia capacidades 2500BASE-X e registra `qca,qca8386`. [0376](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0376-net-dsa-qca8k-add-QCA8386-support.patch).
- `0375`, `0377`–`0381`: ajustam divisor MDIO após preparar clock fonte, fazem preinit QSDK do MHT, reset externo e clocks UNIPHY; mantêm clocks de acesso críticos; refinam ordem e desfazem habilitações em falhas. Portanto copiar só 0376 não basta: sem sequência correta a leitura de ID pode falhar antes do DSA. O 0381 posterior deve ser considerado ao interpretar a ordem descrita por 0378. [0375](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0375-net-mdio-ipq4019-program-divider-after-clock-setup.patch); [0377](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0377-net-mdio-ipq4019-qca8386-clock-fixup.patch); [0381](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0381-net-mdio-ipq4019-order-and-unwind-clock-initialization.patch).
- `0382`, `0384`, `0385`: acrescentam modos PHY de portas de usuário, configuram pad da CPU port 0 2500BASE-X/SGMII+ e PCS1/clocks do pacote PHY QCA8084 em modo switch, opt-in pelo DT. O 0384 documenta precisamente uma falha enganosa: PHY pode indicar link enquanto nenhum tráfego atravessa a porta CPU. [0384](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0384-net-dsa-qca8k-configure-QCA8386-2500BASE-X-CPU.patch); [0385](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0385-net-phy-qca8084-configure-QCA8386-PCS1-SGMII-plus.patch).
- `0386`, `0387`, `0390` implementam alternativa DSA `qca_8021q`: VLAN de serviço carrega identidade da porta, switch preserva tags, configura lookup seguro/CPU port. O 0390 corrige remoção de tags que fazia o tagger descartar tráfego. [0386](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0386-net-dsa-add-qca-8021q-tag.patch); [0390](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0390-net-dsa-qca8k-preserve-qca-8021q-egress-tags.patch).
- `0392` só expõe diagnóstico `qca8386_athtag` debugfs 0400. Compara endereço correto de EG_GEN_CTRL com endereço antigo identificado como inseguro; texto alerta que configuração parcial de PPE/header/tagger pode parar tráfego ou travar. `0622` amplia observação para linhas físicas e VPs. Não interpretar o nome do arquivo 0392 como prova do estado final da pilha. [0392](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0392-net-ethernet-qualcomm-ppe-add-qca8386-athtag-experiment.patch); [0622](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0622-net-ethernet-qualcomm-ppe-expand-qca8386-athtag-diagnostics.patch).
- `0395` adiciona tagger `qca_4b` separado das alternativas de dois bytes/VLAN e desabilita checksum offload enquanto header software está presente; DTS JDCloud seleciona exatamente `qca_4b`, não `qca_8021q`. [0395](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0395-net-dsa-add-Qualcomm-four-byte-header-tag.patch); [DTS](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/dts/ipq5332-re-cs-08.dts).
- `0629` é implementação efetiva: aloca VPs persistentes por porta DSA QCA4B, programa/verifica mapeamentos ATH ingresso/saída, usa VPs em flow rules, reinjeta exceções através do conduit DSA e expõe contadores. Ajusta `offload_fwd_mark` para que Linux faça flooding de frames enviados só à CPU. Não é apenas observabilidade. [0629](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0629-net-ethernet-qualcomm-ppe-add-qca4b-dsa-vp-offload.patch).
- `0633` separa VLAN serviço/cliente na saída; `0635` habilita ingresso QCA4B com uma VLAN cliente usando chave exata VP+VID+5-tuple e injeção. A alternativa `qca_8021q` ainda rejeita segunda camada VLAN no ingresso por limitação do dissector. Portanto “PPE full” não significa toda topologia ou encapsulamento acelerado. [0633](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0633-net-ethernet-qualcomm-ppe-model-and-compose-service-and-customer-vlan-tags.patch); [0635](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0635-net-ethernet-qualcomm-ppe-offload-qca4b-user-vlan-ingress.patch).
- `0640` coloca VP em quarentena se rollback de ATH/hardware falha e invalida fluxos em mudanças de MAC/MTU/topologia bridge. Sua existência mostra tratamento de riscos concretos de estado de hardware; não permite concluir que esses cenários foram validados no RN02. [0640](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0640-net-ethernet-qualcomm-ppe-harden-qca4b-lifecycle.patch).

### Cadeia mínima para avaliação de integração

Ordem abaixo é lógica e corresponde à sequência numérica do target; não é lista exaustiva suficiente para cherry-pick isolado: há infraestrutura anterior de qca8084/nsscc/PPE/flowtable no mesmo target.

| Etapa | Patches | Código confirmado | Validação física disponível nesta pesquisa |
|---|---|---|---|
| MDIO e switch | 0375–0382 | Clock fonte, reset/preinit MHT, qca8k QCA8386, clocks críticos e capacidades PHY | Referência DTS JDCloud; nenhuma execução RN02 |
| Link CPU e PHY | 0384–0385 | Pad CPU0 2500BASE-X, PCS1 SGMII+, clocks de PHY | Comentários relatam correção de link sem tráfego; sem log RN02 |
| Transporte DSA alternativo | 0386–0387, 0390 | qca_8021q, VLANs serviço e preservação egress | Comentário 0390 diz caminho estável; não prova independente |
| Diagnóstico e transporte escolhido no JDCloud | 0392, 0395, 0622 | Debugfs read-only ATH, qca_4b software e diagnóstico ampliado | DTS JDCloud seleciona qca_4b; nada executado por nós |
| Offload real | 0629 | VPs persistentes, escrita/verificação ATH, flowtable e fallback DSA | Código público; anúncio RN02 alega PPE, sem ligar binário a este SHA |
| VLAN e robustez | 0633, 0635, 0640 | Tags serviço/cliente, ingress QCA4B VLAN, invalidação e quarentena em falhas de rollback | Nenhuma matriz pública de teste RN02 examinada |

Fontes exatas de cada linha são os patches fixados citados acima. Para integração, preservar ordem e dependências da árvore; não aplicar agora ao baseline.

### Inferences
- A série precisa ser portada como conjunto de dependências coerente, começando pelo datapath básico e deixando aceleração de flowtable desligada até testar tráfego e isolamento WAN/LAN. PPE como MAC/EDMA básico é distinto de offload de NAT/roteamento; “sem PPE” no plano deve ser entendido como sem aceleração adicional, não necessariamente sem o driver que move quadros.
- São necessários testes reais de boot frio, reset, link 100/1000/2500, ping bidirecional, DHCP/ARP/broadcast, bridge e isolamento, VLAN e reconexão antes de considerar funcionalidade doméstica; só “link up” é insuficiente.
- Não identifiquei neste escopo prova que impeça absolutamente o port; identifiquei dependências e lacunas que impedem declarar uma imagem segura pronta.

### Gaps
- Não compilei/apliquei esta série ao baseline RN02 nem fiz teste físico. Revisão de patches não substitui compilação, diagnóstico serial e tráfego.
- Sem benchmark RN02 independente ou garantia de equivalência de throughput/recursos à pilha QSDK stock.

## O código JDCloud serve diretamente ao RN02?

### Takeaway
Serve como referência importante de driver, não como DTS ou firmware intercambiável. O DT vivo RN02 revela diferenças de reset, mapeamento de portas e duas ligações CPU de 2,5 Gb/s que a referência JDCloud não reproduz.

### Cited Findings
- O DT RN02 vem de `port-intel/device-tree.tar.gz`, decompilado apenas em `/tmp/rn02-stock.dts`. `soc/mdio@90000`: usa cinco clocks MDIO/UNIPHY, `mdio_clk_fixup`, `phyaddr_fixup=0x0c90f018`, `uniphyaddr_fixup=0x0c90f014`, `phy-reset-gpio` TLMM 45 (flags raw 0), PHYs nos endereços 1–4. Pinctrl inclui MDIO1 GPIO27/28 e MDIO0 GPIO25/26. São bindings QSDK legados; a polaridade do reset deve ser reconciliada com a semântica do driver, não copiada cegamente como GPIO_ACTIVE_HIGH. [Dump local](../../port-intel/device-tree.tar.gz).
- RN02 `ess-switch1@1`: `qcom,ess-switch-qca8386`, `switch_cpu_bmp=0x21` (portas 0 e 5), LAN bitmap `0x0e` (1/2/3), WAN `0x10` (4), ambas portas CPU com `forced-speed=2500`, full duplex, interrupção TLMM23. O switch/PPE interno também força suas portas 1 e 2 a 2500. Isso é evidência DT de topologia configurada; ligação física exata e associação aos conectores precisam de validação. [Dump local](../../port-intel/device-tree.tar.gz).
- JDCloud usa reset GPIO51 active-low, porta0 CPU ligada ao PPE port1/PCS0 a 2500, WAN física switch1 e LAN switch2/3/4; PPE port2 é SFP com modo inicial 10gbase-r. É placa eMMC, não o layout NAND A/B RN02. [DTS JDCloud](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/dts/ipq5332-re-cs-08.dts).
- A configuração 0384 adiciona 2500BASE-X especificamente à CPU port0, e o caminho público JDCloud apenas exercita essa ligação. Não encontrei nesse DTS cobertura da segunda CPU port5 usada no DT stock RN02. [0384](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/patches-6.18/0384-net-dsa-qca8k-configure-QCA8386-2500BASE-X-CPU.patch); [DTS JDCloud](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/dts/ipq5332-re-cs-08.dts).
- O log Ethernet local contém atividade NSS/PPE stock tardia, não log completo de probe/reset do switch; não prova funcionamento desses drivers de Linux 6.18. [Log local](../../port-intel/intel/dmesg-eth.txt).
- O plano local registra initramfs serial-only com NAND e Ethernet ausentes/desabilitados, sem boot físico comprovado; requer recovery e initramfs antes de instalação persistente. Nenhuma novidade de driver satisfaz automaticamente esses gates. [Plano](../../PORT_PLAN.md).

### Inferences
- Proposta mínima futura: reaproveitar driver/clock/PHY, escrever DTS RN02 a partir do dump e inicialmente validar uma porta/uma ligação CPU; aceitar potencial gargalo compartilhado de 2,5 Gb/s nessa fase. Confirmar necessidade da segunda ligação antes de perseguir paridade stock.
- Usar imagem GL-BE6500, BE3600 Pro ou JDCloud porque compartilha IPQ5332 é tecnicamente injustificado. Pode selecionar GPIO errado, armazenamento errado e cortar recuperação/rede.
- Resposta à gravação sob o aspecto Ethernet: teoricamente o port está mais viável; a árvore pesquisada não transforma nosso initramfs atual em imagem de atualização e não elimina boot/recovery/NAND/A-B como bloqueios de instalação.

### Gaps
- Sem prova local do reset físico, leitura switch ID sob novo driver, mapeamento de conectores, necessidade funcional da CPU port5, negociação e estabilidade de links.
- Não há neste escopo validação de upgrade, partição inativa, rollback ou compatibilidade binária da imagem RN02; são decisões bloqueadas pelos gates do plano.
