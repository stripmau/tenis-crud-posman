import os
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from dotenv import load_dotenv

# Cargar variables de entorno
load_dotenv()

app = Flask(__name__)

# Configuración de la base de datos PostgreSQL (local o Render)
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv('DATABASE_URL')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

# =========================
# MODELO: TENIS
# =========================
class Tenis(db.Model):
    __tablename__ = 'tenis'

    id = db.Column(db.Integer, primary_key=True)
    marca = db.Column(db.String(60), nullable=False)
    modelo = db.Column(db.String(80), nullable=False)
    talla = db.Column(db.Numeric(4, 1), nullable=False)
    color = db.Column(db.String(30))
    precio = db.Column(db.Numeric(10, 2), nullable=False, default=0)
    stock = db.Column(db.Integer, nullable=False, default=0)


# =========================
# ENDPOINTS API (JSON)
# =========================

# Obtener todos los tenis
@app.route('/tenis', methods=['GET'])
def get_tenis():
    tenis_lista = Tenis.query.all()
    lista = []
    for t in tenis_lista:
        lista.append({
            "id": t.id,
            "marca": t.marca,
            "modelo": t.modelo,
            "talla": float(t.talla),
            "color": t.color,
            "precio": float(t.precio),
            "stock": t.stock
        })
    return jsonify(lista), 200


# Obtener un tenis por id
@app.route('/tenis/<int:id>', methods=['GET'])
def get_tenis_by_id(id):
    tenis = Tenis.query.get(id)
    if tenis is None:
        return jsonify({"msg": "Tenis no encontrado"}), 404

    return jsonify({
        "id": tenis.id,
        "marca": tenis.marca,
        "modelo": tenis.modelo,
        "talla": float(tenis.talla),
        "color": tenis.color,
        "precio": float(tenis.precio),
        "stock": tenis.stock
    }), 200


# Eliminar un tenis por id
@app.route('/tenis/<int:id>', methods=['DELETE'])
def delete_tenis(id):
    tenis = Tenis.query.get(id)
    if tenis is None:
        return jsonify({"msg": "Tenis no encontrado"}), 404

    db.session.delete(tenis)
    db.session.commit()
    return jsonify({"msg": "Tenis eliminado correctamente"}), 200


# Agregar un nuevo tenis
@app.route('/tenis', methods=['POST'])
def insert_tenis():
    data = request.get_json()

    # Validación mínima
    if not data:
        return jsonify({"msg": "No se enviaron datos"}), 400
    if "marca" not in data or "modelo" not in data or "talla" not in data:
        return jsonify({"msg": "Faltan campos obligatorios: marca, modelo, talla"}), 400

    nuevo = Tenis(
        marca=data["marca"],
        modelo=data["modelo"],
        talla=data["talla"],
        color=data.get("color"),
        precio=data.get("precio", 0),
        stock=data.get("stock", 0)
    )

    db.session.add(nuevo)
    db.session.commit()
    return jsonify({"msg": "Tenis agregado correctamente", "id": nuevo.id}), 201


# Actualizar un tenis por id
@app.route('/tenis/<int:id>', methods=['PUT'])
def update_tenis(id):
    tenis = Tenis.query.get(id)
    if tenis is None:
        return jsonify({"msg": "Tenis no encontrado"}), 404

    data = request.get_json()
    if not data:
        return jsonify({"msg": "No se enviaron datos"}), 400

    if "marca" in data:
        tenis.marca = data["marca"]
    if "modelo" in data:
        tenis.modelo = data["modelo"]
    if "talla" in data:
        tenis.talla = data["talla"]
    if "color" in data:
        tenis.color = data["color"]
    if "precio" in data:
        tenis.precio = data["precio"]
    if "stock" in data:
        tenis.stock = data["stock"]

    db.session.commit()
    return jsonify({"msg": "Tenis actualizado correctamente"}), 200


if __name__ == '__main__':
    app.run(debug=True)