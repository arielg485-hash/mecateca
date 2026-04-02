import { useState } from "react";

export default function BibliotecaVirtualMecatronica() {
  const [menu, setMenu] = useState("dashboard");

  const stats = [
    { titulo: "Recursos", valor: 157, icono: "📚" },
    { titulo: "Usuarios", valor: 248, icono: "👥" },
    { titulo: "Descargas", valor: 1324, icono: "⬇️" },
    { titulo: "Docentes", valor: 18, icono: "🧑‍🏫" },
  ];

  const recursos = [
    { titulo: "Introducción a la Electrónica", materia: "Electrónica", tipo: "Libro", estado: "Publicado" },
    { titulo: "Manual de PLC y Automatización", materia: "Automatización", tipo: "Manual", estado: "Publicado" },
    { titulo: "Programación en C", materia: "Programación", tipo: "Apunte", estado: "Pendiente" },
    { titulo: "Diseño CAD Mecánico", materia: "CAD", tipo: "Guía", estado: "Borrador" },
  ];

  const usuarios = [
    { nombre: "Ariel García", rol: "Administrador", acceso: "Activo" },
    { nombre: "María López", rol: "Docente", acceso: "Activo" },
    { nombre: "Juan Pérez", rol: "Alumno", acceso: "Activo" },
    { nombre: "Lucía Torres", rol: "Docente", acceso: "Pendiente" },
  ];

  const favoritos = [
    "Fundamentos de Programación en C",
    "Manual de Sensores y Actuadores",
    "Prácticas de Física Aplicada",
  ];

  const notificaciones = [
    "Se aprobó un nuevo PDF en Electrónica.",
    "Hay una nueva guía en Automatización Industrial.",
    "3 usuarios solicitaron acceso docente.",
  ];

  return (
    <div className="min-h-screen bg-slate-100 text-slate-800 flex">
      <aside className="w-80 bg-slate-950 text-white p-6 hidden lg:flex flex-col justify-between">
        <div>
          <div className="mb-10">
            <p className="text-sm text-slate-400">Instituto de Mecatrónica</p>
            <h1 className="text-2xl font-bold mt-2">Biblioteca Virtual</h1>
          </div>

          <nav className="space-y-2">
            {[
              ["dashboard", "📊 Dashboard"],
              ["catalogo", "📚 Catálogo"],
              ["usuarios", "👥 Usuarios"],
              ["subidas", "⬆️ Subidas"],
              ["favoritos", "⭐ Favoritos"],
              ["notificaciones", "🔔 Notificaciones"],
              ["config", "⚙️ Configuración"],
            ].map(([id, label]) => (
              <button
                key={id}
                onClick={() => setMenu(id)}
                className={`w-full text-left px-4 py-3 rounded-2xl transition ${
                  menu === id ? "bg-blue-600 text-white" : "hover:bg-white/10 text-slate-300"
                }`}
              >
                {label}
              </button>
            ))}
          </nav>
        </div>

        <div className="bg-white/10 rounded-3xl p-4">
          <p className="text-sm text-slate-300">Usuario conectado</p>
          <p className="font-semibold mt-1">Administrador General</p>
          <p className="text-xs text-slate-400 mt-1">Acceso institucional</p>
        </div>
      </aside>

      <main className="flex-1 p-6 md:p-8 space-y-8 overflow-auto">
        <header className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <h2 className="text-3xl font-bold">Panel Profesional</h2>
            <p className="text-slate-600">Gestión integral de la biblioteca académica digital.</p>
          </div>
          <div className="flex flex-wrap gap-3">
            <input className="px-4 py-3 rounded-2xl border border-slate-200 bg-white min-w-[240px]" placeholder="Buscar recurso, autor o usuario..." />
            <button className="bg-slate-900 text-white px-5 py-3 rounded-2xl font-semibold">+ Nuevo recurso</button>
          </div>
        </header>

        <section className="grid sm:grid-cols-2 xl:grid-cols-4 gap-5">
          {stats.map((item) => (
            <div key={item.titulo} className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
              <div className="flex items-center justify-between">
                <div>
                  <p className="text-slate-500">{item.titulo}</p>
                  <h3 className="text-3xl font-bold mt-2">{item.valor}</h3>
                </div>
                <div className="text-4xl">{item.icono}</div>
              </div>
            </div>
          ))}
        </section>

        <section className="grid xl:grid-cols-3 gap-6">
          <div className="xl:col-span-2 bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
            <div className="flex items-center justify-between mb-6">
              <div>
                <h3 className="text-2xl font-bold">Catálogo académico</h3>
                <p className="text-slate-600">Recursos disponibles en la biblioteca institucional.</p>
              </div>
              <div className="flex gap-3">
                <select className="px-4 py-2 rounded-2xl border border-slate-200 bg-white"><option>Materia</option></select>
                <select className="px-4 py-2 rounded-2xl border border-slate-200 bg-white"><option>Estado</option></select>
              </div>
            </div>

            <div className="space-y-4">
              {recursos.map((r, i) => (
                <div key={i} className="bg-slate-50 rounded-3xl p-5 border border-slate-100 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
                  <div>
                    <div className="flex gap-2 flex-wrap mb-3">
                      <span className="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm font-medium">{r.tipo}</span>
                      <span className="bg-slate-200 text-slate-700 px-3 py-1 rounded-full text-sm font-medium">{r.materia}</span>
                    </div>
                    <h4 className="text-xl font-bold">{r.titulo}</h4>
                    <p className="text-sm text-slate-500 mt-1">Estado: {r.estado}</p>
                  </div>
                  <div className="flex gap-3 flex-wrap">
                    <button className="px-4 py-2 rounded-2xl border border-slate-200 bg-white">Editar</button>
                    <button className="px-4 py-2 rounded-2xl border border-slate-200 bg-white">Vista previa</button>
                    <button className="px-4 py-2 rounded-2xl bg-slate-900 text-white">Descargar</button>
                  </div>
                </div>
              ))}
            </div>
          </div>

          <div className="space-y-6">
            <div className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
              <h3 className="text-xl font-bold mb-4">Mis favoritos</h3>
              <ul className="space-y-3 text-slate-700">
                {favoritos.map((f, i) => (
                  <li key={i} className="border-b border-slate-100 pb-3 last:border-none">⭐ {f}</li>
                ))}
              </ul>
            </div>

            <div className="bg-gradient-to-br from-blue-700 to-cyan-600 text-white rounded-3xl p-6 shadow-lg">
              <h3 className="text-xl font-bold">Mis descargas</h3>
              <p className="mt-3 text-cyan-50">Tus archivos más consultados estarán disponibles aquí.</p>
              <div className="mt-5 bg-white/10 rounded-2xl p-4">
                <p className="text-3xl font-bold">42</p>
                <p className="text-sm text-cyan-100">descargas este mes</p>
              </div>
            </div>
          </div>
        </section>

        <section className="grid xl:grid-cols-2 gap-6">
          <div className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
            <div className="flex items-center justify-between mb-6">
              <div>
                <h3 className="text-2xl font-bold">Gestión de usuarios</h3>
                <p className="text-slate-600">Administración de accesos y roles institucionales.</p>
              </div>
              <button className="bg-blue-700 text-white px-4 py-2 rounded-2xl font-semibold">+ Agregar</button>
            </div>

            <div className="space-y-4">
              {usuarios.map((u, i) => (
                <div key={i} className="bg-slate-50 rounded-2xl p-4 border border-slate-100 flex items-center justify-between gap-4">
                  <div>
                    <p className="font-semibold">{u.nombre}</p>
                    <p className="text-sm text-slate-500">{u.rol}</p>
                  </div>
                  <span className="text-sm px-3 py-1 rounded-full bg-slate-200 text-slate-700 font-medium">{u.acceso}</span>
                </div>
              ))}
            </div>
          </div>

          <div className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
            <div className="flex items-center justify-between mb-6">
              <div>
                <h3 className="text-2xl font-bold">Notificaciones</h3>
                <p className="text-slate-600">Actividad reciente dentro del sistema.</p>
              </div>
              <span className="bg-emerald-100 text-emerald-700 px-3 py-1 rounded-full text-sm font-medium">3 nuevas</span>
            </div>

            <div className="space-y-4">
              {notificaciones.map((n, i) => (
                <div key={i} className="rounded-2xl bg-slate-50 border border-slate-100 p-4">
                  <p>{n}</p>
                </div>
              ))}
            </div>
          </div>
        </section>

        <section className="grid xl:grid-cols-2 gap-6">
          <div className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
            <h3 className="text-2xl font-bold mb-5">Subir nuevo material</h3>
            <div className="space-y-3">
              <input className="w-full px-4 py-3 rounded-2xl border border-slate-200" placeholder="Título del recurso" />
              <input className="w-full px-4 py-3 rounded-2xl border border-slate-200" placeholder="Autor / Docente" />
              <div className="grid grid-cols-2 gap-3">
                <select className="px-4 py-3 rounded-2xl border border-slate-200 bg-white"><option>Seleccionar materia</option></select>
                <select className="px-4 py-3 rounded-2xl border border-slate-200 bg-white"><option>Tipo de archivo</option></select>
              </div>
              <textarea className="w-full px-4 py-3 rounded-2xl border border-slate-200 min-h-[120px]" placeholder="Descripción"></textarea>
              <button className="w-full bg-emerald-600 text-white py-3 rounded-2xl font-semibold">Guardar y publicar</button>
            </div>
          </div>

          <div className="bg-slate-950 text-white rounded-3xl p-6 shadow-lg">
            <h3 className="text-2xl font-bold mb-5">Modo oscuro / Vista institucional</h3>
            <div className="rounded-3xl bg-white/10 p-5 h-[320px] flex flex-col justify-between">
              <div>
                <p className="text-slate-300 text-sm">Vista previa del entorno</p>
                <h4 className="text-xl font-bold mt-2">Biblioteca Virtual Profesional</h4>
                <p className="text-slate-400 mt-3 text-sm">Diseño administrativo pensado para docentes, alumnos y gestión institucional.</p>
              </div>
              <div className="grid grid-cols-2 gap-3">
                <div className="bg-white/10 rounded-2xl p-4">
                  <p className="text-sm text-slate-300">Backups</p>
                  <p className="text-2xl font-bold">Automáticos</p>
                </div>
                <div className="bg-white/10 rounded-2xl p-4">
                  <p className="text-sm text-slate-300">Seguridad</p>
                  <p className="text-2xl font-bold">Alta</p>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>
    </div>
  );
}
