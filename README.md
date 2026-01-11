<!DOCTYPE html>
<html lang="pt-AO">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>C2 Educação - Tecnologia que simplifica a educação</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-blue: #1e3a8a;
            --light-blue: #3b82f6;
            --accent-green: #10b981;
            --accent-orange: #f97316;
            --white: #ffffff;
            --light-gray: #f3f4f6;
            --text-dark: #1f2937;
            --text-gray: #6b7280;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: var(--primary-blue);
            color: var(--white);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--white);
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            transition: color 0.3s;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: var(--accent-green);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary-blue) 0%, var(--light-blue) 100%);
            color: var(--white);
            padding: 5rem 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.95;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary {
            background: var(--accent-green);
            color: var(--white);
        }

        .btn-primary:hover {
            background: #059669;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(16, 185, 129, 0.3);
        }

        .btn-secondary {
            background: var(--white);
            color: var(--primary-blue);
        }

        .btn-secondary:hover {
            background: var(--light-gray);
            transform: translateY(-2px);
        }

        /* Sections */
        section {
            padding: 4rem 0;
        }

        section:nth-child(even) {
            background: var(--light-gray);
        }

        h2 {
            font-size: 2.2rem;
            margin-bottom: 1rem;
            color: var(--primary-blue);
            text-align: center;
        }

        h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--primary-blue);
        }

        .section-subtitle {
            text-align: center;
            color: var(--text-gray);
            font-size: 1.1rem;
            margin-bottom: 3rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Problem Section */
        .problem-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .problem-item {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            border-left: 4px solid var(--accent-orange);
        }

        .problem-item h3 {
            color: var(--accent-orange);
            margin-bottom: 0.5rem;
        }

        /* How It Works */
        .steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .step {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s;
        }

        .step:hover {
            transform: translateY(-5px);
        }

        .step-number {
            background: var(--accent-green);
            color: var(--white);
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: bold;
            margin: 0 auto 1rem;
        }

        /* Benefits */
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .benefit-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            text-align: center;
        }

        .benefit-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        /* Form Section */
        .form-container {
            background: var(--white);
            padding: 3rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            max-width: 700px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--primary-blue);
        }

        input[type="text"],
        input[type="email"],
        input[type="tel"],
        input[type="number"],
        input[type="file"],
        select,
        textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e5e7eb;
            border-radius: 5px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        input:focus,
        select:focus,
        textarea:focus {
            outline: none;
            border-color: var(--light-blue);
        }

        textarea {
            resize: vertical;
            min-height: 100px;
        }

        .required {
            color: var(--accent-orange);
        }

        /* Payment Section */
        .pricing-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            max-width: 600px;
            margin: 2rem auto;
            border-top: 4px solid var(--accent-green);
        }

        .price {
            font-size: 2rem;
            color: var(--accent-green);
            font-weight: bold;
            text-align: center;
            margin: 1rem 0;
        }

        .payment-info {
            background: var(--light-gray);
            padding: 1.5rem;
            border-radius: 8px;
            margin: 1.5rem 0;
        }

        /* Security Section */
        .security-features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .security-item {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            display: flex;
            align-items: start;
            gap: 1rem;
        }

        .security-icon {
            font-size: 2.5rem;
            color: var(--accent-green);
        }

        /* Footer */
        footer {
            background: var(--primary-blue);
            color: var(--white);
            padding: 3rem 0 1rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            color: var(--white);
            margin-bottom: 1rem;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.5rem;
        }

        .footer-links a {
            color: var(--white);
            text-decoration: none;
            opacity: 0.8;
            transition: opacity 0.3s;
        }

        .footer-links a:hover {
            opacity: 1;
            color: var(--accent-green);
        }

        .footer-bottom {
            border-top: 1px solid rgba(255,255,255,0.1);
            padding-top: 1rem;
            text-align: center;
            opacity: 0.8;
        }

        .slogan {
            font-style: italic;
            color: var(--accent-green);
            font-size: 1.1rem;
            margin-top: 0.5rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 1.8rem;
            }

            h2 {
                font-size: 1.8rem;
            }

            .nav-links {
                gap: 1rem;
                font-size: 0.9rem;
            }

            .form-container {
                padding: 1.5rem;
            }

            .cta-buttons {
                flex-direction: column;
            }
        }

        .alert {
            padding: 1rem;
            border-radius: 5px;
            margin: 1rem 0;
            display: none;
        }

        .alert-success {
            background: #d1fae5;
            color: #065f46;
            border: 1px solid #10b981;
        }

        .alert-error {
            background: #fee2e2;
            color: #991b1b;
            border: 1px solid #ef4444;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <div class="logo">C2 Educação</div>
            <ul class="nav-links">
                <li><a href="#inicio">Início</a></li>
                <li><a href="#problema">O Problema</a></li>
                <li><a href="#solucao">Solução</a></li>
                <li><a href="#beneficios">Benefícios</a></li>
                <li><a href="#envio">Enviar Pauta</a></li>
                <li><a href="#pagamento">Pagamento</a></li>
                <li><a href="#contactos">Contactos</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="hero">
        <div class="container">
            <h1>Transformamos mini-pautas em pautas completas<br>— rápido, seguro e sem stress</h1>
            <p>Digitalizamos e processamos as suas mini-pautas escolares, eliminando o trabalho manual e reduzindo erros</p>
            <div class="cta-buttons">
                <a href="#envio" class="btn btn-primary">Enviar Mini-Pauta</a>
                <a href="#contactos" class="btn btn-secondary">Solicitar Demonstração</a>
            </div>
        </div>
    </section>

    <!-- O Problema -->
    <section id="problema">
        <div class="container">
            <h2>O Problema que Resolvemos</h2>
            <p class="section-subtitle">As escolas enfrentam desafios significativos no preenchimento de pautas escolares físicas</p>
            <div class="problem-list">
                <div class="problem-item">
                    <h3>Trabalho Manual Excessivo</h3>
                    <p>Professores precisam ditar aluno por aluno, nome por nome, nota por nota — um processo demorado e cansativo.</p>
                </div>
                <div class="problem-item">
                    <h3>Erros Frequentes</h3>
                    <p>O processo manual aumenta significativamente a probabilidade de erros de transcrição e cálculo de médias.</p>
                </div>
                <div class="problem-item">
                    <h3>Desgaste Físico e Psicológico</h3>
                    <p>Horas de trabalho repetitivo causam fadiga, stress e frustração nos professores e equipa administrativa.</p>
                </div>
                <div class="problem-item">
                    <h3>Atrasos na Entrega</h3>
                    <p>O tempo gasto no preenchimento manual atrasa a disponibilização das pautas finais aos alunos e encarregados.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Nossa Solução -->
    <section id="solucao">
        <div class="container">
            <h2>Como Funciona a Nossa Solução</h2>
            <p class="section-subtitle">Processo simples e eficiente em apenas 4 passos</p>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Envio da Mini-Pauta</h3>
                    <p>A escola envia a mini-pauta em formato PDF ou imagem através do nosso formulário online seguro.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Digitalização e Processamento</h3>
                    <p>A C2 Educação digitaliza e processa todos os dados com precisão e segurança.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Pagamento</h3>
                    <p>A escola realiza o pagamento e envia o comprovativo para validação.</p>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <h3>Download da Pauta Final</h3>
                    <p>Após confirmação do pagamento, a pauta completa é liberada para download imediato.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefícios -->
    <section id="beneficios">
        <div class="container">
            <h2>Benefícios para a Sua Escola</h2>
            <p class="section-subtitle">Transforme a gestão de pautas da sua instituição</p>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon">⏱️</div>
                    <h3>Economia de Tempo</h3>
                    <p>Reduza horas de trabalho manual para poucos minutos de processamento automático.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">✓</div>
                    <h3>Redução de Erros</h3>
                    <p>Elimine erros de transcrição e cálculo com nosso sistema preciso e confiável.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">😊</div>
                    <h3>Menos Stress</h3>
                    <p>Liberte os professores do trabalho repetitivo e cansativo para focarem no que realmente importa: ensinar.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">📊</div>
                    <h3>Organização</h3>
                    <p>Mantenha todas as pautas organizadas, digitais e facilmente acessíveis quando necessário.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🔒</div>
                    <h3>Segurança</h3>
                    <p>Proteção total dos dados escolares com sistemas seguros e confidenciais.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">💰</div>
                    <h3>Custo-Benefício</h3>
                    <p>Investimento acessível que gera retorno imediato em produtividade e qualidade.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Envio de Mini-Pauta -->
    <section id="envio">
        <div class="container">
            <h2>Enviar Mini-Pauta</h2>
            <p class="section-subtitle">Preencha o formulário abaixo para enviar a mini-pauta da sua escola</p>
            <div class="form-container">
                <div id="envioAlert" class="alert"></div>
                <form id="envioPautaForm">
                    <div class="form-group">
                        <label for="nomeEscola">Nome da Escola <span class="required">*</span></label>
                        <input type="text" id="nomeEscola" name="nomeEscola" required>
                    </div>
                    <div class="form-group">
                        <label for="turma">Turma / Classe <span class="required">*</span></label>
                        <input type="text" id="turma" name="turma" placeholder="Ex: 10ª Classe, Turma A" required>
                    </div>
                    <div class="form-group">
                        <label for="disciplina">Disciplina <span class="required">*</span></label>
                        <input type="text" id="disciplina" name="disciplina" placeholder="Ex: Matemática, Português" required>
                    </div>
                    <div class="form-group">
                        <label for="periodo">Período Letivo <span class="required">*</span></label>
                        <select id="periodo" name="periodo" required>
                            <option value="">Selecione o período</option>
                            <option value="1">1º Trimestre</option>
                            <option value="2">2º Trimestre</option>
                            <option value="3">3º Trimestre</option>
                            <option value="anual">Anual</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="numeroAlunos">Número de Alunos <span class="required">*</span></label>
                        <input type="number" id="numeroAlunos" name="numeroAlunos" min="1" required>
                    </div>
                    <div class="form-group">
                        <label for="miniPauta">Upload da Mini-Pauta <span class="required">*</span></label>
                        <input type="file" id="miniPauta" name="miniPauta" accept=".pdf,.jpg,.jpeg,.png" required>
                        <small style="color: var(--text-gray);">Formatos aceites: PDF, JPG, PNG (máx. 10MB)</small>
                    </div>
                    <div class="form-group">
                        <label for="observacoes">Observações</label>
                        <textarea id="observacoes" name="observacoes" placeholder="Informações adicionais ou requisitos especiais"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="email">Email de Contacto <span class="required">*</span></label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="telefone">Telefone <span class="required">*</span></label>
                        <input type="tel" id="telefone" name="telefone" required>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Enviar Mini-Pauta</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Pagamento -->
    <section id="pagamento">
        <div class="container">
            <h2>Informações de Pagamento</h2>
            <p class="section-subtitle">Pagamento simples e transparente por aluno processado</p>
            
            <div class="pricing-card">
                <h3>Valor do Serviço</h3>
                <div class="price">300 Kz por aluno</div>
                <p style="text-align: center; color: var(--text-gray);">ou</p>
                <div class="price">350 Kz por aluno (processamento prioritário)</div>
                
                <div class="payment-info">
                    <h3>Métodos de Pagamento</h3>
                    <ul style="list-style-position: inside;">
                        <li>Transferência bancária</li>
                        <li>Depósito bancário</li>
                        <li>Multicaixa Express</li>
                    </ul>
                </div>

                <div style="background: #fff3cd; padding: 1rem; border-radius: 5px; margin: 1rem 0; border-left: 4px solid var(--accent-orange);">
                    <strong>Importante:</strong> Após realizar o pagamento, envie o comprovativo através do formulário abaixo. A pauta final só será liberada após confirmação do pagamento.
                </div>
            </div>

            <div class="form-container" style="margin-top: 2rem;">
                <h3 style="text-align: center; margin-bottom: 1.5rem;">Enviar Comprovativo de Pagamento</h3>
                <div id="pagamentoAlert" class="alert"></div>
                <form id="pagamentoForm">
                    <div class="form-group">
                        <label for="referenciaEscola">Nome da Escola <span class="required">*</span></label>
                        <input type="text" id="referenciaEscola" name="referenciaEscola" required>
                    </div>
                    <div class="form-group">
                        <label for="emailPagamento">Email <span class="required">*</span></label>
                        <input type="email" id="emailPagamento" name="emailPagamento" required>
                    </div>
                    <div class="form-group">
                        <label for="valorPago">Valor Pago (Kz) <span class="required">*</span></label>
                        <input type="number" id="valorPago" name="valorPago" required>
                    </div>
                    <div class="form-group">
                        <label for="comprovativo">Comprovativo de Pagamento <span class="required">*</span></label>
                        <input type="file" id="comprovativo" name="comprovativo" accept=".pdf,.jpg,.jpeg,.png" required>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Enviar Comprovativo</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Segurança -->
    <section id="seguranca">
        <div class="container">
            <h2>Segurança e Confidencialidade</h2>
            <p class="section-subtitle">Os seus dados estão protegidos connosco</p>
            <div class="security-features">
                <div class="security-item">
                    <div class="security-icon">🔒</div>
                    <div>
                        <h3>Proteção de Dados</h3>
                        <p>Todos os dados escolares são armazenados com criptografia e protocolos de segurança avançados.</p>
                    </div>
                </div>
                <div class="security-item">
                    <div class="security-icon">👤</div>
                    <div>
                        <h3>Acesso Restrito</h3>
                        <p>Apenas pessoal autorizado tem acesso às pautas e informações dos alunos.</p>
                    </div>
                </div>
                <div class="security-item">
                    <div class="security-icon">🗑️</div>
                    <div>
                        <h3>Eliminação Segura</h3>
                        <p>Após a entrega da pauta final, todos os dados são eliminados de forma segura conforme acordado.</p>
                    </div>
                </div>
                <div class="security-item">
                    <div class="security-icon">📋</div>
                    <div>
                        <h3>Confidencialidade Total</h3>
                        <p>Compromisso com a privacidade e não partilha de informações com terceiros.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contactos -->
    <section id="contactos">
        <div class="container">
            <h2>Entre em Contacto</h2>
            <p class="section-subtitle">Estamos aqui para ajudar a sua escola a digitalizar o processo de pautas</p>
            <div class="form-container">
                <div id="contactoAlert" class="alert"></div>
                <form id="contactoForm">
                    <div class="form-group">
                        <label for="nomeContacto">Nome Completo <span class="required">*</span></label>
                        <input type="text" id="nomeContacto" name="nomeContacto" required>
                    </div>
                    <div class="form-group">
                        <label for="instituicao">Instituição / Escola</label>
                        <input type="text" id="instituicao" name="instituicao">
                    </div>
                    <div class="form-group">
                        <label for="emailContacto">Email <span class="required">*</span></label>
                        <input type="email" id="emailContacto" name="emailContacto" required>
                    </div>
                    <div class="form-group">
                        <label for="telefoneContacto">Telefone <span class="required">*</span></label>
                        <input type="tel" id="telefoneContacto" name="telefoneContacto" required>
                    </div>
                    <div class="form-group">
                        <label for="assunto">Assunto <span class="required">*</span></label>
                        <select id="assunto" name="assunto" required>
                            <option value="">Selecione o assunto</option>
                            <option value="demonstracao">Solicitar Demonstração</option>
                            <option value="informacao">Pedir Informações</option>
                            <option value="suporte">Suporte Técnico</option>
                            <option value="parceria">Proposta de Parceria</option>
                            <option value="outro">Outro</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="mensagem">Mensagem <span class="required">*</span></label>
                        <textarea id="mensagem" name="mensagem" required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Enviar Mensagem</button>
                </form>
                
                <div style="margin-top: 2rem; padding: 1.5rem; background: var(--light-gray); border-radius: 8px;">
                    <h3 style="margin-bottom: 1rem;">Outras Formas de Contacto</h3>
                    <p><strong>Email:</strong> c2busiiness@gmail.com</p>
                    <p><strong>Telefone:</strong> +244 976 885 509</p>
                    <p><strong>Localização:</strong> Moxico - Luena, Angola</p>
                    <p><strong>Horário:</strong> Segunda a Sexta, 8h - 17h</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <div class="logo" style="margin-bottom: 1rem;">C2 Educação</div>
                    <p class="slogan">Tecnologia que simplifica a educação</p>
                    <p style="margin-top: 1rem; opacity: 0.8;">Transformamos o processo de gestão de pautas escolares, tornando-o mais rápido, preciso e eficiente para todas as escolas de Angola.</p>
                </div>
                
                <div class="footer-section">
                    <h3>Links Rápidos</h3>
                    <ul class="footer-links">
                        <li><a href="#inicio">Início</a></li>
                        <li><a href="#problema">O Problema</a></li>
                        <li><a href="#solucao">Nossa Solução</a></li>
                        <li><a href="#beneficios">Benefícios</a></li>
                        <li><a href="#envio">Enviar Mini-Pauta</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3>Serviços</h3>
                    <ul class="footer-links">
                        <li><a href="#pagamento">Pagamento</a></li>
                        <li><a href="#seguranca">Segurança</a></li>
                        <li><a href="#contactos">Contactos</a></li>
                        <li><a href="#contactos">Demonstração</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3>Contacto</h3>
                    <p>📧 c2busiiness@gmail.com</p>
                    <p>📞 +244 976 885 509</p>
                    <p>📍 Moxico - Luena, Angola</p>
                    <p style="margin-top: 1rem; opacity: 0.8;">Seg - Sex: 8h às 17h</p>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2025 C2 Educação. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling para links de navegação
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Função para mostrar alertas
        function showAlert(formId, message, type) {
            const alertDiv = document.getElementById(formId + 'Alert');
            alertDiv.textContent = message;
            alertDiv.className = `alert alert-${type}`;
            alertDiv.style.display = 'block';
            
            setTimeout(() => {
                alertDiv.style.display = 'none';
            }, 5000);
        }

        // Form de Envio de Pauta
        document.getElementById('envioPautaForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const numeroAlunos = document.getElementById('numeroAlunos').value;
            const nomeEscola = document.getElementById('nomeEscola').value;
            const file = document.getElementById('miniPauta').files[0];
            
            // Validação de tamanho de arquivo
            if (file && file.size > 10 * 1024 * 1024) {
                showAlert('envio', 'O arquivo não pode ter mais de 10MB.', 'error');
                return;
            }
            
            // Simulação de envio (em produção, isto seria uma chamada API real)
            showAlert('envio', `Obrigado, ${nomeEscola}! A sua mini-pauta com ${numeroAlunos} alunos foi recebida com sucesso. Entraremos em contacto em breve com as informações de pagamento.`, 'success');
            
            // Limpar formulário
            this.reset();
            
            // Scroll suave para secção de pagamento
            setTimeout(() => {
                document.getElementById('pagamento').scrollIntoView({ behavior: 'smooth' });
            }, 2000);
        });

        // Form de Pagamento
        document.getElementById('pagamentoForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const escola = document.getElementById('referenciaEscola').value;
            const valor = document.getElementById('valorPago').value;
            const file = document.getElementById('comprovativo').files[0];
            
            if (file && file.size > 5 * 1024 * 1024) {
                showAlert('pagamento', 'O comprovativo não pode ter mais de 5MB.', 'error');
                return;
            }
            
            showAlert('pagamento', `Comprovativo recebido, ${escola}! O pagamento de ${valor} Kz está em análise. Receberá a pauta final por email após confirmação (normalmente em 24h).`, 'success');
            
            this.reset();
        });

        // Form de Contacto
        document.getElementById('contactoForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const nome = document.getElementById('nomeContacto').value;
            const assunto = document.getElementById('assunto').options[document.getElementById('assunto').selectedIndex].text;
            
            showAlert('contacto', `Obrigado, ${nome}! A sua mensagem sobre "${assunto}" foi enviada com sucesso. Responderemos em breve.`, 'success');
            
            this.reset();
        });

        // Calculadora de preço dinâmica
        const numeroAlunosInput = document.getElementById('numeroAlunos');
        if (numeroAlunosInput) {
            numeroAlunosInput.addEventListener('input', function() {
                const numAlunos = parseInt(this.value) || 0;
                const precoNormal = numAlunos * 300;
                const precoPrioritario = numAlunos * 350;
                
                // Pode adicionar um elemento para mostrar o cálculo ao utilizador
                console.log(`Preço normal: ${precoNormal} Kz | Prioritário: ${precoPrioritario} Kz`);
            });
        }

        // Validação de arquivo em tempo real
        document.querySelectorAll('input[type="file"]').forEach(input => {
            input.addEventListener('change', function() {
                const file = this.files[0];
                const maxSize = this.id === 'miniPauta' ? 10 : 5;
                
                if (file) {
                    const fileSize = file.size / 1024 / 1024; // em MB
                    const validTypes = ['application/pdf', 'image/jpeg', 'image/png', 'image/jpg'];
                    
                    if (fileSize > maxSize) {
                        alert(`O arquivo não pode ter mais de ${maxSize}MB.`);
                        this.value = '';
                        return;
                    }
                    
                    if (!validTypes.includes(file.type)) {
                        alert('Apenas são aceites arquivos PDF, JPG ou PNG.');
                        this.value = '';
                        return;
                    }
                }
            });
        });

        // Animação ao scroll (elementos aparecem quando visíveis)
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Aplicar animação a cards e steps
        document.querySelectorAll('.step, .benefit-card, .problem-item, .security-item').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(el);
        });

        // Menu mobile responsivo
        const createMobileMenu = () => {
            const nav = document.querySelector('nav');
            const navLinks = document.querySelector('.nav-links');
            
            if (window.innerWidth <= 768 && !document.querySelector('.mobile-menu-btn')) {
                const menuBtn = document.createElement('button');
                menuBtn.className = 'mobile-menu-btn';
                menuBtn.innerHTML = '☰';
                menuBtn.style.cssText = 'background: none; border: none; color: white; font-size: 1.5rem; cursor: pointer; display: block;';
                
                menuBtn.addEventListener('click', () => {
                    navLinks.classList.toggle('active');
                });
                
                nav.insertBefore(menuBtn, navLinks);
            }
        };

        window.addEventListener('resize', createMobileMenu);
        createMobileMenu();
    </script>
</body>
</html>