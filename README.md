# Quanto a bandeira pesa na conta

Abra `dist/index.html`, mantendo os arquivos de `dist` juntos. Informe consumo, tarifa e adicional da bandeira em reais por 100 kWh. A ferramenta calcula energia, adicional e subtotal.

Valores são informados manualmente. Impostos, iluminação pública, descontos e outras cobranças não estão incluídos; o subtotal não é uma previsão completa da fatura. A integração com tarifas e bandeiras atualizadas permanece pendente.

HTML, CSS e JavaScript estáticos.

Execute `node --test tests/*.test.js` para verificar o cálculo da bandeira e do subtotal.
