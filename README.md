import { useState } from 'react';

export default function CalendarioRehabilitacion() {
  const dias = [
    'Lunes',
    'Martes',
    'Miércoles',
    'Jueves',
    'Viernes',
    'Sábado',
    'Domingo'
  ];

  const horarios = [
    '08:00',
    '09:00',
    '10:00',
    '11:00',
    '12:00',
    '13:00',
    '14:00',
    '15:00',
    '16:00',
    '17:00',
    '18:00',
    '19:00',
    '20:00',
    '21:00'
  ];

  const kines = [
    'Todos',
    'Cristian Caro',
    'Dharnel Díaz',
    'Allison Jaque',
    'Francisca Silva',
    'Issabot Ibañez',
    'José Pérez De Arce'

  ];

  const [filtroKine, setFiltroKine] = useState('Todos');
  const [contador, setContador] = useState(0);

  return (
    <div className="p-6 bg-slate-100 min-h-screen">
      <div className="max-w-7xl mx-auto bg-white rounded-3xl shadow-xl p-6">
        <div className="flex flex-col md:flex-row justify-between gap-4 items-start md:items-center mb-6">
          <div>
            <h1 className="text-3xl font-bold text-slate-800">
              Calendario Equipo de Rehabilitación
            </h1>
            <p className="text-slate-500 mt-1">
              Registro semanal de terapias kinésicas
            </p>
          </div>

          <div className="flex flex-col gap-3">
          <div className="bg-slate-100 rounded-2xl p-3 shadow-sm border border-slate-200">
            <label className="block text-sm font-semibold text-slate-700 mb-2">
              Filtrar por profesional
            </label>
            <select
              value={filtroKine}
              onChange={(e) => setFiltroKine(e.target.value)}
              className="w-full rounded-xl border border-slate-300 p-2 bg-white"
            >
              {kines.map((kine) => (
                <option key={kine}>{kine}</option>
              ))}
            </select>
          </div>

          <div className="bg-emerald-100 rounded-2xl p-3 border border-emerald-300 shadow-sm">
            <p className="text-sm text-emerald-800 font-semibold">
              Terapias registradas hoy
            </p>
            <p className="text-3xl font-bold text-emerald-700">{contador}</p>
          </div>
        </div>

        <div className="text-right text-sm text-slate-600">
            <p><strong>Equipo de Rehabilitación</strong></p>
            <p>Klgo. Cristian Caro</p>
            <p>Klga. Dharnel Díaz</p>
            <p>Klga. Allison Jaque</p>
            <p>TO Francisca Silva</p>
            <p>Fonoaudióloga Isabot Ibañez</p>
          </div>
        </div>

        <div className="mb-6 grid grid-cols-1 md:grid-cols-4 gap-4">
          <div className="bg-red-50 border border-red-200 rounded-2xl p-4 shadow-sm">
            <h2 className="font-bold text-red-700 mb-2">Alta Prioridad</h2>
            <p className="text-sm text-slate-600">Pacientes que requieren asistencia inmediata o apoyo para baño.</p>
          </div>

          <div className="bg-yellow-50 border border-yellow-200 rounded-2xl p-4 shadow-sm">
            <h2 className="font-bold text-yellow-700 mb-2">Prioridad Media</h2>
            <p className="text-sm text-slate-600">Pacientes con seguimiento funcional y control diario.</p>
          </div>

          <div className="bg-green-50 border border-green-200 rounded-2xl p-4 shadow-sm">
            <h2 className="font-bold text-green-700 mb-2">Estables</h2>
            <p className="text-sm text-slate-600">Pacientes funcionales o con menor requerimiento de asistencia.</p>
          </div>

          <div className="bg-sky-50 border border-sky-200 rounded-2xl p-4 shadow-sm">
            <h2 className="font-bold text-sky-700 mb-2">Notas del Día</h2>
            <p className="text-sm text-slate-600">Indicaciones importantes para el equipo.</p>
          </div>
        </div>

        <div className="overflow-x-auto rounded-2xl border border-slate-200 shadow-md">
          <table className="w-full border-collapse text-sm">
            <thead>
              <tr>
                <th className="border bg-slate-800 text-white p-3 min-w-[100px]">
                  Horario
                </th>
                {dias.map((dia) => (
                  <th
                    key={dia}
                    className="border bg-slate-700 text-white p-3 min-w-[180px]"
                  >
                    {dia}
                  </th>
                ))}
              </tr>
            </thead>

            <tbody>
              {horarios.map((hora) => (
                <tr key={hora}>
                  <td className="border bg-slate-100 font-semibold p-3 text-center">
                    {hora}
                  </td>

                  {dias.map((dia) => (
                    <td key={`${dia}-${hora}`} className="border p-2 align-top h-32 bg-white hover:bg-slate-50 transition-colors">
                      <div className="flex items-center justify-between mb-2">
                        <select className="text-xs rounded-lg border border-slate-300 p-1 bg-white">
                          <option>Prioridad</option>
                          <option>🔴 Alta</option>
                          <option>🟡 Media</option>
                          <option>🟢 Estable</option>
                        </select>

                        <label className="flex items-center gap-1 text-xs text-slate-600">
                          <input
                            type="checkbox"
                            onChange={(e) => {
                              if (e.target.checked) {
                                setContador(contador + 1);
                              } else {
                                setContador(Math.max(0, contador - 1));
                              }
                            }}
                          />
                          Visto
                        </label>
                      </div>

                      <textarea
                        placeholder="Paciente / Respiratorio o Motor / baño asistido..."
                        className="w-full h-20 resize-none outline-none text-sm p-2 rounded-xl bg-slate-50 focus:bg-blue-50 border border-transparent focus:border-blue-300"
                      />
                    </td>
                  ))}
                </tr>
              ))}
            </tbody>
          </table>
        </div>

        <div className="mt-6 grid grid-cols-1 md:grid-cols-4 gap-4">
          <div className="bg-blue-50 rounded-2xl p-4 border border-blue-100 shadow-sm">
            <h2 className="font-semibold text-slate-700 mb-2">Pacientes Prioritarios</h2>
            <textarea
              className="w-full h-32 rounded-xl p-3 outline-none resize-none bg-white"
              placeholder="Agregar pacientes prioritarios..."
            />
          </div>

          <div className="bg-amber-50 rounded-2xl p-4 border border-amber-100 shadow-sm">
            <h2 className="font-semibold text-slate-700 mb-2">Observaciones</h2>
            <textarea
              className="w-full h-32 rounded-xl p-3 outline-none resize-none bg-white"
              placeholder="Observaciones del turno o del equipo..."
            />
          </div>

          <div className="bg-emerald-50 rounded-2xl p-4 border border-emerald-100 shadow-sm">
            <h2 className="font-semibold text-slate-700 mb-2">Objetivos Semanales</h2>
            <textarea
              className="w-full h-32 rounded-xl p-3 outline-none resize-none bg-white"
              placeholder="Objetivos terapéuticos del equipo..."
            />
          </div>
        <div className="bg-violet-50 rounded-2xl p-4 border border-violet-100 shadow-sm">
            <h2 className="font-semibold text-slate-700 mb-2">Área de Atención</h2>
            <div className="flex flex-col gap-2 text-sm">
              <label className="flex items-center gap-2">
                <input type="checkbox" /> Respiratorio
              </label>
              <label className="flex items-center gap-2">
                <input type="checkbox" /> Motor
              </label>
              <label className="flex items-center gap-2">
                <input type="checkbox" /> Neurorehabilitación
              </label>
            </div>
          </div>
        </div>

        <div className="mt-6 flex justify-end">
          <button
            onClick={() => window.print()}
            className="bg-slate-800 hover:bg-slate-700 text-white px-6 py-3 rounded-2xl shadow-lg font-semibold"
          >
            Imprimir Calendario
          </button>
        </div>
      </div>
    </div>
  );
}
