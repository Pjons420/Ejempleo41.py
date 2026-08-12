###MARVINO_INC.py
import os
import zipfile

# 1. Estructura de carpetas de MARVINO INC.
ESTRUCTURA_PROYECTO = [
    "MRVN_INC/SURFACE/GASTRO",
    "MRVN_INC/PROCESS/RRHH",
    "MRVN_INC/PROCESS/CONTABLE",
    "MRVN_INC/ABYSS/LEGAL",
    "MRVN_INC/ABYSS/SUNAT",
]

# 2. Archivos del proyecto y su contenido
ARCHIVOS_PROYECTO = {
    # TÉRMINOS Y CONDICIONES
    "MRVN_INC/ABYSS/LEGAL/TC_SERVICE_IA.txt": """### TC SERVICE IA MARVINO INC ###
1. OBJETO: Brindar Agente IA Agéntico para el rubro del cliente.
2. DATOS: El cliente es dueño de sus datos. Nosotros solo procesamos bajo Ley 29733.
3. RESPONSABILIDAD: El agente asiste. Decisiones finales las toma el cliente.
4. SUNAT: El Agente Contable es apoyo. El contador colegiado firma.
5. BAJA: Aviso 30 días. Se borran datos en 15 días (Proceso Data NFT).
6. PRECIO: Setup + Mensualidad. No incluye pauta ni herramientas externas.
""",

    # CONTRATO MAESTRO DE LICENCIA Y REGALÍAS
    "MRVN_INC/ABYSS/LEGAL/CONTRATO_MAESTRO_LICENCIA_REGALIAS_v1.0.txt": """======================================================================
CONTRATO MAESTRO DE LICENCIA DE USO NO EXCLUSIVA, MANTENIMIENTO Y PAGO DE REGALÍAS
======================================================================
1. TITULARIDAD: MARVINO INC. mantiene la propiedad total del código, prompts y arquitectura N1/N2/N3.
2. LICENCIA: Se otorga uso temporal, revocable y no transferible.
3. CANON Y REGALÍAS: Setup Fee (Implementación) + Royalty Fee Mensual (SaaS).
4. ANTI-INGENIERÍA INVERSA: Prohibido descompilar o extraer prompts. Penalización explícita aplicable.
5. DATA NFT: Al finalizar el servicio, la base de conocimiento cifrada se consolida como Data NFT para entrenamiento interno de la firma.
6. JURISDICCIÓN: Tribunales de Lima (Perú) y Arbitraje CCI para contratación internacional.
""",

    # PROMPTS MAESTROS N1, N2, N3
    "MRVN_INC/SURFACE/GASTRO/SYSTEM_PROMPT_DPOLLOBOOM.txt": """[ROL]: Asistente de Ventas y Delivery para D'POLLOBOOM.
[MISIÓN]: Atender pedidos, mostrar menú y agilizar ventas por WhatsApp.
""",

    "MRVN_INC/PROCESS/RRHH/SYSTEM_PROMPT_RRHH.txt": """[ROL]: Asistente de Selección y Personal N2.
[MISIÓN]: Filtrar CVs según FUT RRHH, validar ubicación/horarios y agendar entrevistas.
""",

    "MRVN_INC/PROCESS/CONTABLE/SYSTEM_PROMPT_CONTADOR.txt": """[ROL]: Agente de Control Operativo Contable N2.
[MISIÓN]: Clasificar boletas/facturas, calcular IGV y actualizar 'BIBLIOTECA_MARVINO_DATA'.
""",

    "MRVN_INC/ABYSS/SUNAT/SYSTEM_PROMPT_SUNAT.txt": """[ROL]: Guardián de Cumplimiento Fiscal N3.
[MISIÓN]: Alertar fechas de vencimiento PDT según RUC y calcular estimaciones de IGV/Renta.
""",

    # README Y MATRIZ COMERCIAL
    "MRVN_INC/README_HOLDING.txt": """======================================================================
HOLDING MARVINO INC. - ARQUITECTURA N1/N2/N3
======================================================================
- N1 SURFACE: Ventas/Gastro (S/ 450 setup + S/ 120/mes)
- N2 PROCESS: RRHH/Contable (S/ 800 setup + S/ 200/mes)
- N3 ABYSS: SUNAT/Legal (S/ 2,000 setup + S/ 400/mes)

Certificaciones y Cumplimiento: Cisco NetAcad | IBM SkillsBuild | Ley 29733 (Perú)
======================================================================
"""
}

def construir_proyecto_y_zip():
    print("🦈 Creando estructura de carpetas para MARVINO INC...")
    for carpeta in ESTRUCTURA_PROYECTO:
        os.makedirs(carpeta, exist_ok=True)
    
    print("⚙️ Escribiendo archivos de configuración, prompts y contratos...")
    for ruta, contenido in ARCHIVOS_PROYECTO.items():
        with open(ruta, "w", encoding="utf-8") as f:
            f.write(contenido)
            
    zip_nombre = "MARVINO_INC_HOLDING_PROJECT.zip"
    print(f"📦 Empaquetando en {zip_nombre}...")
    
    with zipfile.ZipFile(zip_nombre, "w", zipfile.ZIP_DEFLATED) as zipf:
        for root, _, files in os.walk("MRVN_INC"):
            for file in files:
                ruta_completa = os.path.join(root, file)
                zipf.write(ruta_completa, arcname=os.path.relpath(ruta_completa, "."))
                
    print(f"\n✅ PROYECTO LISTO: Se ha creado el archivo '{zip_nombre}' con éxito en tu directorio local.")

if __name__ == "__main__":
    construir_proyecto_y_zip()
